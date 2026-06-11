# Research: sources/bpf-next/lib/netdev-notifier-error-inject.c

Source group: `group-003978-c094cf751f66`
Grouped report: `Docs/researches/groups/group-003978-c094cf751f66_research.md`

## `sources/bpf-next/lib/netdev-notifier-error-inject.c`
- Purpose: loadable error-injection module for netdevice notifier chains.
- Important symbols/configuration: `priority` module parameter; `netdev_notifier_err_inject.actions` includes registration, MTU/name changes, pre-up, type change, post-init, and upper-device change hooks.
- Dependencies: shared notifier error-injection support, debugfs, and netdevice notifier registration APIs.
- Integration role: test/debug mechanism for forcing failures in selected netdevice notifier events.
- Risks/study notes: supported injection points are explicitly enumerated; like the memory variant, cleanup is simple and tied to notifier registration lifecycle.
