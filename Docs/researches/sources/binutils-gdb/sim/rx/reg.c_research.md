# Research: sources/binutils-gdb/sim/rx/reg.c

Source group: `group-000642-84c5dd1d7721`
Grouped report: `Docs/researches/groups/group-000642-84c5dd1d7721_research.md`

## `sources/binutils-gdb/sim/rx/reg.c`
Purpose: central RX simulator register/flag model, plus trace-friendly formatting and stack/heap collision tracking.

Important symbols/configuration:
- Global simulator knobs: `verbose`, `trace`, `enable_counting`, `rx_in_gdb`.
- Architectural state: global `regs` (`regs_type` from `cpu.h`), `step_result`, `heapbottom`, `heaptop`.
- Register metadata: `reg_names[]`, size helpers `b2mask[]`, `b2signbit[]`, signed bounds tables.
- Accessors/mutators: `get_reg`, `put_reg`, `get_reg64`, `put_reg64`.
- Flag helpers: `condition_true`, `set_flags`, `set_oszc`, `set_szc`, `set_osz`, `set_sz`, `set_zc`, `set_c`.
- Trace/state diff helpers: `trace_register_changes`, `psw2str`, `fpsw2str`.

Dependencies:
- `cpu.h` for register layout/enums/macros like `FLAGBIT_*`, `FLAG_*`, register IDs.
- `trace.h` for source-location lookup during stack/heap collision reporting.
- `bfd.h`/`defs.h` for shared simulator/platform types.

Integration role:
- `rx.c` relies on this file for all architectural register access and condition/flag evaluation.
- Stack pointer is virtualized through register id `0`, switching between `USP` and `ISP` based on `FLAGBIT_U`.
- Trace output here is the main low-level visibility layer for stepping/debugging.

Risks:
- Extensive global mutable state makes reentrancy/thread-safety unlikely.
- `put_reg` special-cases stack collision detection and exits the process on collision.
- `fpsw` write semantics are nontrivial and partly synthetic (`FSUM`), easy to break if modified casually.
- Invalid register IDs abort immediately.

Study notes:
- Read `put_reg` and `get_reg_i` first; they encode the simulator’s architectural register mapping.
- The flag setters are the contract used by arithmetic semantics in `rx.c`.
- `oldregs` is only for trace diffing, not architectural rollback.
