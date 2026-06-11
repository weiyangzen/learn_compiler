# Research: sources/bpf-next/arch/sparc/lib/VISsave.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/VISsave.S`
Implements `VISenter`, the low-level helper used by VIS entry macros to save FPU/VIS state into thread context. Important state is in `TI_FPDEPTH`, `TI_FPSAVED`, `TI_XFSR`, `TI_GSR`, and `TI_FPREGS`; the function handles nested FP users, conditionally saves lower/upper halves of the FPU register file, and claims preemption safety in the comment. Integration role is foundational for all VIS-based memcpy/page routines; risk is subtle per-thread save-depth logic and tight coupling to thread_info layout.
