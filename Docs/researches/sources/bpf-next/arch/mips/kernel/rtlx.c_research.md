# Research: sources/bpf-next/arch/mips/kernel/rtlx.c

Source group: `group-000788-21ca154bfbf9`
Grouped report: `Docs/researches/groups/group-000788-21ca154bfbf9_research.md`

## `sources/bpf-next/arch/mips/kernel/rtlx.c`
Purpose: Shared-memory RTLX channel protocol and character-device file operations for Linux <-> service-processor messaging.

Important symbols/configuration: global `rtlx`, `channel_wqs`, `rtlx_notify`, `aprp_hook`, channel operations `rtlx_open/release/read_poll/write_poll/read/write`, and `rtlx_fops`.

Dependencies/integration: Uses VPE shared pointer discovery (`vpe_get_shared`), MIPS MT interrupt kick via `_interrupt_sp`, wake queues, mutexes, and module init/exit via `rtlx_module_init/exit` supplied by `rtlx-mt.c`.

Risks: Ring-buffer correctness depends on paired memory barriers and “never fill completely” convention; open/init path has several blocking/wakeup races around SP startup/stopping; `rtlx` is global mutable shared state.

Study notes: Read/write paths are straightforward circular-buffer transfers; open path is the trickiest part because it lazily resolves and validates the shared RTLX structure.
