# Research: sources/bpf-next/lib/of-reconfig-notifier-error-inject.c

Source group: `group-003979-bdfc20a66040`
Grouped report: `Docs/researches/groups/group-003979-bdfc20a66040_research.md`

## `sources/bpf-next/lib/of-reconfig-notifier-error-inject.c`
Purpose: module that injects failures into the OF reconfiguration notifier chain.
Important symbols: module parameter `priority`; static `reconfig_err_inject.actions` enumerates `OF_RECONFIG_*` events; init creates debugfs state via `notifier_err_inject_init()` and registers `of_reconfig_notifier_register()`.
Dependencies: generic notifier-injection library/header and OF notifier APIs.
Integration role: a concrete consumer of the reusable notifier error-injection framework for device-tree reconfiguration testing.
Risks: debugfs directory is removed on register failure, but no extra rollback beyond that; only listed events are injectable.
Study notes: structurally identical to the PM variant; differences are the action table and notifier registration API.
