# Research: sources/bpf-next/arch/x86/boot/compressed/tdcall.S

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/compressed/tdcall.S`
Assembly wrapper that simply includes shared TDX hypercall assembly from `../../coco/tdx/tdcall.S`. Its integration role is to make the TDX call path available inside the compressed boot build without duplicating logic.
