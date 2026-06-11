# Research: sources/bpf-next/lib/notifier-error-inject.h

Source group: `group-003979-bdfc20a66040`
Grouped report: `Docs/researches/groups/group-003979-bdfc20a66040_research.md`

## `sources/bpf-next/lib/notifier-error-inject.h`
Purpose: shared type/macro definitions for notifier fault injection modules.
Important symbols: `struct notifier_err_inject_action` describes one event-to-error mapping; `NOTIFIER_ERR_INJECT_ACTION(x)` fills `.name` and `.val`; `struct notifier_err_inject` embeds a `notifier_block` followed by a flexible array of actions terminated by an all-zero sentinel.
Dependencies: `debugfs`, `notifier.h`; `atomic.h` is included but not used in the visible snippet.
Integration role: header contract consumed by `notifier-error-inject.c` and specific injector modules.
Risks: flexible-array lifetime/layout is caller-managed; sentinel termination is mandatory.
Study notes: the pattern is intentionally minimal so modules can define a static `struct notifier_err_inject` with inline `.actions`.
