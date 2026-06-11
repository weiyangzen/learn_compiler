# Research: sources/bpf-next/arch/loongarch/kernel/kfpu.c

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/kfpu.c`
Purpose: kernel-mode FPU/SIMD critical-section helpers. Important symbols are `kernel_fpu_begin`, `kernel_fpu_end`, per-CPU `in_kernel_fpu`/`euen_current`, and init hook `init_euen_mask`; begin saves current task FP/LSX/LASX state based on current EUEN bits, enables the configured execution units, and zeroes FCSR. Dependencies include CSR_EUEN semantics, exported assembly save/restore routines from `fpu.S`, and preemption/BH control. Integration role: lets kernel subsystems borrow FP/SIMD state without corrupting task context. Risks/study notes: explicitly non-reentrant; callers must serialize nesting, and correctness depends on whether interrupts were already disabled because lock/unlock behavior changes.
