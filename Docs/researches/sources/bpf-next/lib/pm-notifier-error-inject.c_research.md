# Research: sources/bpf-next/lib/pm-notifier-error-inject.c

Source group: `group-003979-bdfc20a66040`
Grouped report: `Docs/researches/groups/group-003979-bdfc20a66040_research.md`

## `sources/bpf-next/lib/pm-notifier-error-inject.c`
Purpose: module that injects failures into the PM notifier chain.
Important symbols: module parameter `priority`; static `pm_notifier_err_inject.actions` lists `PM_HIBERNATION_PREPARE`, `PM_SUSPEND_PREPARE`, and `PM_RESTORE_PREPARE`; init/exit register and unregister the PM notifier while managing the debugfs subtree.
Dependencies: generic notifier injection layer and PM notifier APIs.
Integration role: concrete test/debug module layered on the generic notifier error-injection infrastructure.
Risks: only preparation-phase PM events are exposed here; directory cleanup on registration failure is manual.
Study notes: behavior mirrors the OF module almost exactly, making it a good comparison point for the shared framework.
