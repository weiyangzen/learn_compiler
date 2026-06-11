# Research: sources/binutils-gdb/sim/m68hc11/interp.c

Source group: `group-000627-2b83c34b00da`
Grouped report: `Docs/researches/groups/group-000627-2b83c34b00da_research.md`

## `sources/binutils-gdb/sim/m68hc11/interp.c`
- Purpose: top-level simulator frontend for 68HC11/68HC12, responsible for simulator open/configure/reset/run flows, device-tree defaults, BFD/ELF integration, and register accessors.
- Important symbols/config: `sim_open`, `sim_prepare_for_program`, `sim_hw_configure`, `sim_board_reset`, `sim_engine_run`, `m68hc11_reg_fetch`, `m68hc11_reg_store`, and device info lists `dev_list_68hc11` / `dev_list_68hc12`.
- Dependencies: BFD, ELF `e_flags`, simulator core/framework APIs, hardware tree/parser APIs, and generated interpreter entry points `cpu_interp_m6811` / `cpu_interp_m6812`.
- Integration role: this is the simulator’s glue layer, building the default memory map and device tree, selecting the right CPU core, then driving instruction execution and event processing.
- Risks: several paths and behaviors are hardcoded, including default memory regions, device node names, and the reset event `hw_port_event (hw_cpu, 3, 0)` using a raw port index; board configuration is split between ELF-derived state and device-tree defaults, which makes startup behavior easy to misread.
- Study notes: banked-memory support depends on linker-defined symbols probed via `trace_sym_value`; `sim_hw_configure` is the place to trace why a default device exists even when no explicit board description was supplied.
