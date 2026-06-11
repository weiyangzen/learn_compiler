# Research: sources/binutils-gdb/sim/ppc/e500_registers.h

Source group: `group-000636-041f828a2a80`
Grouped report: `Docs/researches/groups/group-000636-041f828a2a80_research.md`

## `sources/binutils-gdb/sim/ppc/e500_registers.h`
Defines e500-specific architectural state additions and bit constants. It introduces `accreg`, `msr_e500_spu_enable`, the `spefscr_*` bit enum, `struct e500_regs` with high GPR halves plus accumulator, and convenience macros `ACC`, `GPRH`, and `EVR`. Integration role is extending the core register model for SPE/e500 instructions. Study notes: `EVR(N)` explicitly casts low halves to avoid sign-extension clobbering the upper 32 bits, which is an easy semantic trap.
