# Research: sources/bpf-next/arch/microblaze/lib/mulsi3.S

Source group: `group-000766-8441918d3488`
Grouped report: `Docs/researches/groups/group-000766-8441918d3488_research.md`

## `sources/bpf-next/arch/microblaze/lib/mulsi3.S`
Implements `__mulsi3`, the MicroBlaze 32-bit signed multiply helper used when hardware/compiler needs a libgcc-style routine. Inputs are `r5`/`r6`, result in `r3`.

It normalizes operand signs, does a shift/add multiply loop (`srl`, `addc`, `add`), then negates the result if the original signs differed via `r4 = r5 ^ r6`. Integration is low-level ABI support for compiler-generated arithmetic. Risk points: signed overflow is not specially handled, and correctness depends on MicroBlaze carry semantics in the `srl`/`addc` sequence. Study the branch-delay usage around `bgeid`/`bneid` and the zero fast paths.
