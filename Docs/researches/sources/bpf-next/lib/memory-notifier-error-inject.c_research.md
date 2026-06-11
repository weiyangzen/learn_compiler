# Research: sources/bpf-next/lib/memory-notifier-error-inject.c

Source group: `group-003978-c094cf751f66`
Grouped report: `Docs/researches/groups/group-003978-c094cf751f66_research.md`

## `sources/bpf-next/lib/memory-notifier-error-inject.c`
- Purpose: loadable error-injection module for memory hotplug notifier chains.
- Important symbols/configuration: configurable `priority` module parameter; `memory_notifier_err_inject.actions` exposes injection points for `MEM_GOING_ONLINE` and `MEM_GOING_OFFLINE`.
- Dependencies: generic notifier error-injection support from local `"notifier-error-inject.h"`, debugfs, and memory notifier registration APIs.
- Integration role: test/debug tooling to force notifier failures and validate memory-hotplug error handling.
- Risks/study notes: cleanup path removes debugfs on registration failure; visible action surface is limited to the events listed here.
