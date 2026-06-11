# Research: sources/binutils-gdb/sim/m32r/decode2.c

Source group: `group-000621-87c6b3f64979`
Grouped report: `Docs/researches/groups/group-000621-87c6b3f64979_research.md`

## `sources/binutils-gdb/sim/m32r/decode2.c`
- Purpose: generated instruction decoder for `m32r2f`, extended for dual-issue/parallel execution and a larger ISA.
- Important symbols/config: `NOPAR (-1)` sentinel, `m32r2f_insn_sem[]` entries carrying `type`, `index`, `sfmt`, `par_index`, and `write_index`, and `m32r2f_init_idesc_table` wiring `par_idesc` chains from normal decode to parallel form to writeback form.
- Dependencies: same CGEN simulator stack as `decode.c`; additionally depends on `IDESC.par_idesc` existing and on the much larger enum space from `decode2.h`.
- Integration role: beyond ordinary decode, this file builds the scheduling metadata for parallel execution. For instructions that can dual-issue, the normal instruction descriptor links to a `PAR_*` descriptor, which links again to a `WRITE_*` descriptor.
- Notable visible behavior: ISA coverage is broader than `m32rbf`, adding `jc/jnc`, `bcl/bncl`, saturating arithmetic, compare-equal/compare-zero, byte/halfword divide/remainder variants, store-plus byte/halfword forms, `sc/snc`, and multi-accumulator instructions.
- Risks: the `init_idesc_table` dual `if (t->par_index != NOPAR)` blocks assume `write_index` is valid whenever `par_index` is; generation errors here would corrupt the IDESC chain. As in `decode.c`, raw register pointer capture and heavy field-struct reuse make debugging subtle.
- Study notes: this file is the clearest evidence that `m32r2f` models split-phase execution. The `insn_sem` table is more than an opcode catalog; it is also the parallel scheduling map.
