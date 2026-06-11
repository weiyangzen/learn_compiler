# Research: sources/bpf-next/arch/x86/kernel/fpu/Makefile

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/fpu/Makefile`
Build manifest for x86 FPU support. It currently always includes `init.o bugs.o core.o regset.o signal.o xstate.o` into `obj-y`. Dependencies and integration are purely Kbuild-level: this file determines which implementation units participate in the built-in x86 kernel FPU subsystem. Study note: `xstate.o` is referenced here but not shown in the prompt, so any behavior depending on XSAVE internals extends beyond the visible subset.
