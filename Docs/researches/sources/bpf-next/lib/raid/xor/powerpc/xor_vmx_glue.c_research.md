# Research: sources/bpf-next/lib/raid/xor/powerpc/xor_vmx_glue.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/powerpc/xor_vmx_glue.c`
- PowerPC Altivec glue: disables preemption, enables kernel Altivec, runs `xor_gen_altivec_inner()`, then restores state.
- Exposes `xor_block_altivec` as the selectable template. Risk: preemption/state management is manual here, so this wrapper is mandatory for correctness.
