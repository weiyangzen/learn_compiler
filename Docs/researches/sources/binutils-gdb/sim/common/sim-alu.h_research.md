# Research: sources/binutils-gdb/sim/common/sim-alu.h

Source group: `group-000600-fbec077559ec`
Grouped report: `Docs/researches/groups/group-000600-fbec077559ec_research.md`

## `sources/binutils-gdb/sim/common/sim-alu.h`
- Purpose: macro-only integer ALU layer for 8/16/32/64-bit two’s-complement arithmetic, with explicit carry/borrow and signed-overflow tracking for simulator instruction semantics.
- Important symbols: `ALU{8,16,32,64}_BEGIN/SET`, arithmetic ops like `ADD`, `ADDC`, `SUBC`, `SUBB`, `NEG`, and result/status macros such as `*_HAD_CARRY_BORROW`, `*_HAD_OVERFLOW`, `*_RESULT`.
- Dependencies/integration: depends on `symcat.h` concatenation helpers and bit macros like `LSBIT32`; intended to be included from `sim-main.h`, with target code providing `ALU*_END` wrappers that commit result/status into CPU state.
- Risks: several visible macro inconsistencies look bug-prone: generic aliases use `_SET_CARRY`, `_HAD_CARRY`, `_CARRY_RESULT` while concrete macros are named `_SET_CARRY_BORROW`, `_HAD_CARRY_BORROW`, `_CARRY_BORROW_RESULT`; `ALU16_ADD` passes `alu8add_val`; `ALU64_SUBB` shifts overflow by `31` instead of `63`; 8/16-bit logical ops are stubbed via `error(...)`.
- Study notes: 8/16-bit variants track carry/overflow by widening into host ints, while 32/64-bit variants compute flags manually to avoid assuming wider host arithmetic.
