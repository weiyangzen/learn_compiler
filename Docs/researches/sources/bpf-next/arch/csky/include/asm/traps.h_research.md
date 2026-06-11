# Research: sources/bpf-next/arch/csky/include/asm/traps.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/include/asm/traps.h`
Enumerates C-SKY exception vectors and declares trap handlers and resume/page-fault entrypoints. `VEC_*` constants, `vec_base[]`, `VEC_INIT`, and handlers like `do_trap_*`, `trap_c`, `do_notify_resume`, and `do_page_fault` drive both early vector setup and runtime dispatch. Risk is that vector numbers are ABI/hardware-facing and must stay aligned with assembly and trap decoding.
