---
layout: default
title: OpenSIPS Examples
hide_title: true
description: A catalogue of OpenSIPS configurations covering route types, registration, load balancing, SBC, RTPProxy media, accounting, fraud detection, rate limiting and Redis caching.
---

<div class="hero" markdown="0">
  <h1>OpenSIPS Examples</h1>
  <p>
    Working <code>opensips.cfg</code> files for the roles an OpenSIPS server can take:
    registrar, stateless and stateful proxy, load balancer, session border controller
    and media relay. Each example is self contained and can be read on its own.
  </p>
  <div class="hero-actions">
    <a class="button" href="{{ '/minimal/' | relative_url }}">Start with a minimal config</a>
    <a class="button secondary" href="{{ site.github_repo_url }}">Browse the repository</a>
  </div>
</div>

OpenSIPS is a *"multi-functional, multi-purpose signaling SIP server used by carriers, telecoms or
ITSPs"*. Its routing logic is split across route blocks that fire at different points in a
transaction, so most of these examples are organised around which block does the work.

{% for category in site.data.examples %}
<section class="category" id="{{ category.id }}" markdown="0">
  <h2>{{ category.name }}</h2>
  <p>{{ category.blurb }}</p>
  <div class="cards">
    {%- for item in category.items %}
    <a class="card" href="{{ item.path | prepend: '/' | relative_url }}">
      <strong>{{ item.title }}</strong>
      <span>{{ item.desc }}</span>
    </a>
    {%- endfor %}
  </div>
</section>
{% endfor %}

<section class="category" id="notes" markdown="0">
  <h2>Notes</h2>
  <p>Reference material that applies across the examples.</p>
  <div class="cards">
    {%- for ref in site.data.references %}
    <a class="card" href="{{ ref.path | prepend: '/' | relative_url }}">
      <strong>{{ ref.title }}</strong>
      <span>{{ ref.desc }}</span>
    </a>
    {%- endfor %}
  </div>
</section>

## The route blocks

| Block | Fires when |
|-------|------------|
| `route` | A SIP request arrives and needs a routing decision. |
| `branch_route` | Each outgoing branch leaves, from inside `t_relay()`. |
| `failure_route` | A negative final reply comes back and the transaction can be retried. |
| `onreply_route` | A reply passes through on its way to the caller. |
| `local_route` | OpenSIPS itself generates a request rather than relaying one. |
| `error_route` | A parsing or script error occurs. |
| `startup_route` | The server starts, before any traffic is accepted. |
| `timer_route` | A configured interval elapses. |
| `event_route` | A module raises an event. |

## Running an example

```bash
git clone https://github.com/altanai/opensipsexamples.git
cd opensipsexamples/<example>

# check the configuration; returns 0 when it is valid
opensips -C opensips.cfg

# run in the foreground with logging to stderr
opensips -f opensips.cfg -E -D
```

Set `listen`, `mpath` and any database URLs to match your host first. Module and core versions must
agree, otherwise OpenSIPS refuses to load the module with a `version_control` error — see
[the installation notes](INSTALL.md). Every change to the configuration needs a restart.
