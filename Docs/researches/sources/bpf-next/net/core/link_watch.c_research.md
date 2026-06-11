# Research: sources/bpf-next/net/core/link_watch.c

Source group: `group-004048-0d449f8275ac`
Grouped report: `Docs/researches/groups/group-004048-0d449f8275ac_research.md`

## `sources/bpf-next/net/core/link_watch.c`
Purpose: deferred link-state notification and operational-state policy engine for network devices. Important symbols: `default_operstate()` and `rfc2863_policy()` compute/set `dev->operstate` from carrier, dormant, testing, and lower-layer relationships; `linkwatch_fire_event()` marks a device pending and schedules delayed work, with `linkwatch_urgent_event()` deciding whether to bypass rate limiting; `__linkwatch_run_queue()` drains `lweventlist` with per-loop budget and qdisc/carrier handling via `linkwatch_do_dev()`; sync helpers let callers process or clean pending events directly. Dependencies/config: uses workqueues, rtnl/device op locking, reference tracking (`netdev_hold`, tracker free), jiffies-based throttling, and qdisc activation/deactivation. Integration role: isolates asynchronous link transitions from direct driver paths and standardizes netlink-visible operstate changes. Risks/study notes: list and refcount handling are subtle because devices can be unregistered while events are pending; urgent/non-urgent scheduling intentionally rate-limits flapping but may delay notifications.
