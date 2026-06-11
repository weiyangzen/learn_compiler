# Research: sources/binutils-gdb/sim/cris/dv-cris_900000xx.c

Source group: `group-000606-f1ae2e8a2494`
Grouped report: `Docs/researches/groups/group-000606-f1ae2e8a2494_research.md`

## `sources/binutils-gdb/sim/cris/dv-cris_900000xx.c`
- Purpose: tiny memory-mapped device that intercepts writes in the `0x900000xx` range and turns specific magic patterns into `cris_break_13_handler` calls; anything else is treated as unmapped memory.
- Important symbols: `cris_io_write_buffer` checks for exact writes to `0x90000004` and `0x90000008`; `attach_regs` reads the required `"reg"` property and attaches the device to the parent bus; `cris_900000xx_finish` installs the write handler; `dv_cris_900000xx_descriptor[]` registers the device.
- Behavior: writing bytes `{4,0,0,0x90}` to `0x90000004` triggers `cris_break_13_handler(cpu, 1, 0, ...)`; writing `{8,0,0,0x90}` to `0x90000008` triggers the same handler with code `34`. All other writes raise `sim_core_unmapped_signal`.
- Dependencies: simulator core APIs for current CPU and PC (`hw_system_cpu`, `CPU_PC_GET`), signaling (`sim_core_signal`), register-property parsing, and bus attachment.
- Integration role: looks like a test/support shim for special break handling rather than a general peripheral. It maps a fixed address convention into simulator trap behavior.
- Risks: behavior is extremely pattern-specific and write-only; unsupported accesses deliberately fault. The empty device-private struct indicates all behavior is hardcoded in the handler, so extension would require code changes rather than property-driven configuration.
- Study notes: if researching trap/test plumbing, follow `cris_break_13_handler` from these two entry points. The `"reg"` property is mandatory even though only write interception matters.
