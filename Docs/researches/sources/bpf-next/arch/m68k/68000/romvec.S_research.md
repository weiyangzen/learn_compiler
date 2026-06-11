# Research: sources/bpf-next/arch/m68k/68000/romvec.S

Source group: `group-000753-96d83a49e49c`
Grouped report: `Docs/researches/groups/group-000753-96d83a49e49c_research.md`

## `sources/bpf-next/arch/m68k/68000/romvec.S`
- Purpose: ROM-resident initial vector table for 68000 CPUs.
- Important symbols/config: `e_vectors` in `.romvec`; initial SP is `CONFIG_RAMBASE+CONFIG_RAMSIZE-4`, reset PC is `_start`, vector 2 is `buserr`, most exception slots point to `trap`, and TRAP #0 maps to `system_call`.
- Dependencies: depends on `_start`, `buserr`, `trap`, and `system_call` being provided elsewhere; uses build-time config for RAM top.
- Integration role: provides the earliest architectural entry/exception vectors before RAM vector setup in `trap_init()`.
- Risks/study notes: many vectors are zero-filled at the end, so behavior for those slots depends on hardware/ROM expectations. Initial SP calculation assumes RAM is contiguous and immediately usable at the configured top.
