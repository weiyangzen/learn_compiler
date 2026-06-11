# Research: sources/binutils-gdb/sim/cr16/interp.c

Source group: `group-000603-7605deff2200`
Grouped report: `Docs/researches/groups/group-000603-7605deff2200_research.md`

## `sources/binutils-gdb/sim/cr16/interp.c`
Purpose: CR16 simulator interpreter front-end, handling simulator open/init, opcode hash-table construction, instruction decode/operand extraction, step/run loops, register fetch/store hooks, and signal delivery. Important symbols are `hash_entry`, `hash_table`, `lookup_hash`, `get_operands`, `do_run`, `step_once`, `sim_open`, `sim_engine_run`, `sim_create_inferior`, and `cr16_reg_fetch/store`; decode depends on global `Simops[]`, global `State`, and `OP[]`. Dependencies are generic sim runtime (`sim_state_alloc`, `sim_parse_args`, `sim_config`, event loop APIs), BFD start-address handling, CR16 syscall mapping, and memory access macros from `cr16-sim.h`. Integration role: it is the runtime dispatcher between fetched machine code and semantic functions; visible risks include global-state non-reentrancy, a hand-built opcode hash that is hard to reason about, unusual operand decoding/sign handling, and what appears to be a likely width bug in `cr16_reg_store` for `R12`-`R15` using `cr16_extract_unsigned_integer(..., 2)` while reporting/storing 32-bit registers.
