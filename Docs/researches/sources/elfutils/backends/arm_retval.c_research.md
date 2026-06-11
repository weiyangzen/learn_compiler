# Research: sources/elfutils/backends/arm_retval.c

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/backends/arm_retval.c`
Purpose: computes ARM EABI return-value locations. Scalars up to 16 bytes use `r0..r3` pieces, while larger or aggregate returns use a hidden-address convention via `DW_OP_breg0`.

Dependencies: libdw DIE inspection and predefined register-piece DWARF ops. Integration role: ABI-accurate return-value recovery for ARM functions.

Risks/study notes: this implementation is intentionally simpler than AArch64; it does not model VFP return conventions here. Arrays/structs of size `<= 4` are special-cased back into integer-register returns.
