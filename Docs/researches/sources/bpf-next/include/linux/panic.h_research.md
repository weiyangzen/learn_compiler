# Research: sources/bpf-next/include/linux/panic.h

Source group: `group-003795-c6a786e4fa55`
Grouped report: `Docs/researches/groups/group-003795-c6a786e4fa55_research.md`

## `sources/bpf-next/include/linux/panic.h`
Purpose: public kernel panic/oops/taint interface. Important symbols are `panic()`, `vpanic()`, NMI/oops helpers, panic coordination state (`panic_cpu`, `panic_redirect_cpu`, `panic_try_start()`), sysctl/config variables (`panic_timeout`, `panic_on_oops`, `panic_on_warn`, `panic_on_taint*`), and taint flag definitions plus `add_taint()` / `print_tainted*()`. Dependencies are minimal (`compiler_attributes.h`, `stdarg.h`, `types.h`) but integration role is global: architecture code, warning/oops paths, crash handling, and lockdep tainting all consume this ABI. Risks/study notes: some constants must remain assembly-safe macros, not enums; panic synchronization is cross-CPU stateful, so callers must use the helper protocol rather than touching globals directly.
