# Research: sources/bpf-next/lib/raid/xor/powerpc/xor_vmx.h

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/powerpc/xor_vmx.h`
- Header declaring `xor_gen_altivec_inner()` for linkage between the Altivec implementation and the state-management wrapper.
- The comment makes the design intent explicit: no Altivec instructions should escape the enable/disable block.
