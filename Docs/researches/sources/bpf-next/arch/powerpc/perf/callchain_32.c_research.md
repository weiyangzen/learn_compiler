# Research: sources/bpf-next/arch/powerpc/perf/callchain_32.c

Source group: `group-000838-a729f764ad4e`
Grouped report: `Docs/researches/groups/group-000838-a729f764ad4e_research.md`

## `sources/bpf-next/arch/powerpc/perf/callchain_32.c`
Purpose: 32-bit user-space callchain walker, including signal-frame unwinding.

Important symbols/configuration: local compatibility typedefs smooth PPC32-on-PPC64 differences; `signal_frame_32` and `rt_signal_frame_32` model non-RT and RT signal stacks; `is_*sigreturn_32_address()` and `sane_*_32_frame()` validate trampoline/frame pairs; `signal_frame_32_regs()` resolves saved register blocks; `perf_callchain_user_32()` walks frame pointers, restarts from saved user registers when a signal frame is found.

Dependencies/integration: uses `__read_user_stack()` from `callchain.h`, VDSO symbol helpers, task MM/VDSO state, and PowerPC register index constants like `PT_NIP`, `PT_LNK`, `PT_R1`.

Risks: signal-frame recognition is heuristic and layout-sensitive; alternate signal stack transitions are handled via unsigned frame-size comparisons, which is subtle but intentional; failed nofault reads abort the entire walk.

Study notes: the main value here is the signal trampoline handling. Normal frame walking is straightforward; signal recovery is the architecture-specific complexity.
