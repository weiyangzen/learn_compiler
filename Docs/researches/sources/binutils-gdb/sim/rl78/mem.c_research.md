# Research: sources/binutils-gdb/sim/rl78/mem.c

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/rl78/mem.c`
- Purpose: RL78 memory model, special-address/device emulation, mirror mapping, trace printing, and alignment/error traps.
- Important symbols/config: global `memory[MEM_SIZE]`, `initted[]`, ROM/RAM bounds, mirror configuration, special registers/peripherals (`SDR00`, `TS0`, `MDUC`, `MDAL`...); public accessors `mem_put_*`, `mem_get_*`, `mem_get_pc`, `sign_ext`.
- Dependencies/integration: used by CPU, loader, tracer, and executor; `decode_jmp_buf` is used for misalignment/break-style traps; interacts with timing globals from `rl78.c`.
- Risks/study notes: several hardware behaviors are hardcoded, especially G13 multiply/divide and timer TM00; `mem_get_si` appears suspicious because the top byte uses `address + 2` again rather than `+ 3`; code optionally contains disabled uninitialized-read diagnostics; mirrored ROM reads add cycle penalties.
