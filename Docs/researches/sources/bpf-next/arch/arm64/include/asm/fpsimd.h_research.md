# Research: sources/bpf-next/arch/arm64/include/asm/fpsimd.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/fpsimd.h`
Purpose: main arm64 FPSIMD/SVE/SME state management API and vector-length metadata. Key symbols: `cpu_fp_state`, `fpsimd_*`, `sve_*`, `sme_*`, `vl_info`, `cpacr_save_enable_kernel_sve/sme`, size calculators like `sve_state_size()` and `sme_state_size()`. Depends on ptrace/signal context formats, sysregs, per-CPU state, and CPU capability enable hooks; integrates with context switch, signal ABI, EFI runtime calls, and userspace VL control. Risks/study: behavior is highly config- and feature-dependent, especially around SVE/SME coexistence and effective state synchronization.
