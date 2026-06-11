# Research: sources/bpf-next/kernel/debug/debug_core.h

Source group: `group-003910-b2319dd44c5a`
Grouped report: `Docs/researches/groups/group-003910-b2319dd44c5a_research.md`

## `sources/bpf-next/kernel/debug/debug_core.h`
Purpose: private interface between the debug core and debugger frontends/stubs.

Important symbols/configuration:
- `struct kgdb_state` carries exception metadata, active CPU, target thread, regs, and NMI send synchronization.
- `struct debuggerinfo_struct` is the per-CPU debugger snapshot shared with the core.
- Declares breakpoint helpers, `dbg_io_get_char()`, GDB stub APIs, and KDB hooks.
- Defines control flags like `DCPU_WANT_MASTER`, `DCPU_IS_SLAVE`, and special return codes `DBG_PASS_EVENT` / `DBG_SWITCH_CPU_EVENT`.

Dependencies/integration:
- Included by `debug_core.c`, `gdbstub.c`, and KDB code.

Risks:
- The flag values and shared structs are concurrency-critical ABI within the debugger subsystem.

Study notes:
- Use this header as the map before reading `debug_core.c` and `gdbstub.c`.
