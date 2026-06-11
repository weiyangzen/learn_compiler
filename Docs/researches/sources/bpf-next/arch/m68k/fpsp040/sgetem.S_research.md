# Research: sources/bpf-next/arch/m68k/fpsp040/sgetem.S

Source group: `group-000755-c3af2beb39ce`
Grouped report: `Docs/researches/groups/group-000755-c3af2beb39ce_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/sgetem.S`
- Purpose: implements `fgetexp`/`fgetman` and denormal variants.
- Important symbols: `sgetexp`, `sgetexpd`, `sgetman`, `sgetmand`, local helper `shft`.
- Dependencies: external `nrm_set`; uses `a0` as operand pointer and `USER_FPCR` to clear precision/mode when extracting mantissas.
- Integration role: simple utility kernels reached from `do_func`; they expose exponent/mantissa decomposition without full transcendental machinery.
- Risks: `sgetexpd` and `sgetmand` mutate the input operand in-place while normalizing/shifting; callers must supply scratchable operand storage.
- Study notes: `sgetman` forces exponent to `+/-0x3fff`, while denormal mantissa extraction first left-shifts until the integer bit becomes visible.
