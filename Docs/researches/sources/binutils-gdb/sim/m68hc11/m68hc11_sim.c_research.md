# Research: sources/binutils-gdb/sim/m68hc11/m68hc11_sim.c

Source group: `group-000628-a6e1cfe9ea0d`
Grouped report: `Docs/researches/groups/group-000628-a6e1cfe9ea0d_research.md`

## `sources/binutils-gdb/sim/m68hc11/m68hc11_sim.c`
- Purpose: implements CPU initialization/reset/restart, indexed-address decoding, data movement helpers, special-instruction behavior, single-step execution, memory fault handling, and CLI option handling for the 68HC11/68HC12 simulator.
- Important symbols/configuration: `cpu_options` exposes `--cpu-reset`, `--emulos`, `--cpu-config`, `--bootstrap`; `cpu_get_indexed_operand_addr` implements HC12 indexed modes; `cpu_move8/16`, `cpu_dbcc`, `cpu_exg`, `cpu_special`, and `cpu_single_step` are core execution helpers.
- Dependencies/integration: relies on `m68hc11-sim.h` inline helpers, generated interpreters via `cpu_interpretor`, interrupt subsystem calls, simulator halt APIs, and memory access helpers; `cpu_special` bridges decoded pseudo-ops to actual behavior.
- Risks/study notes: `cpu_return` is empty, so any intended frame bookkeeping is absent here; reset initializes some timer compare bytes but appears asymmetric (`TOC4_H` is not set while `TOC4_L` is), worth checking against hardware spec; `sim_memory_error` uses `vsprintf` into a fixed buffer; ELF-start mode changes `WAI`/illegal-op semantics into process exit behavior.
