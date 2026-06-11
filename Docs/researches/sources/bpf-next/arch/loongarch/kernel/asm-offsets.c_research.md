# Research: sources/bpf-next/arch/loongarch/kernel/asm-offsets.c

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/kernel/asm-offsets.c`
- Purpose/keys: emits assembly-visible offsets and constants for `pt_regs`, `task_struct`, `thread_info`, `thread_struct`, FPU/LBT state, MM structures, signal frames, SMP boot data, KVM arch state, and VDSO page counts.
- Deps/role: generated output synchronizes C layout with handwritten asm.
- Risks/notes: this file is the coupling point for many headers; any structural change without regenerated offsets breaks entry/switch/KVM asm immediately.
