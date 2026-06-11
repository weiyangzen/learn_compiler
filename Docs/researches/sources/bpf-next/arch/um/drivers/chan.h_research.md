# Research: sources/bpf-next/arch/um/drivers/chan.h

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/chan.h`
Purpose: shared interface for UML channel objects used by console/TTY backends.

Important symbols/configuration: `struct chan` stores backend ops, direction flags, `fd_in`/`fd_out`, primary/backend state, and membership in active/free lists. Declares parsing, I/O, activation, close, SIGWINCH, window-size, and config-string helpers.

Dependencies/integration: depends on `chan_user.h` for `chan_ops` and on `line.h` for line ownership. `line.c`, `ssl.c`, and `stdio_console.c` use these APIs.

Risks/study notes: the split between `fd_in` and `fd_out` matters in time-travel blocking-output mode. `primary` drives error propagation and control-path behavior across many call sites.
