# Research: sources/bpf-next/arch/loongarch/kernel/fpu.S

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/fpu.S`
Purpose: low-level save/restore/init paths for LoongArch FP, LSX, LASX, and parts of LBT-adjacent FP state exposed to signal/ptrace style context buffers. Important symbols are `_save_fp`, `_restore_fp`, `_save_lsx`, `_restore_lsx`, `_save_lasx`, `_restore_lasx`, `_init_fpu`, and the `_save_*_context` / `_restore_*_context` entry points; the `EX` macro wraps faultable loads/stores with extable recovery to `.L_fpu_fault`. Dependencies include LoongArch CSR/FPU instruction macros, config gates like `CONFIG_CPU_HAS_LSX/LASX/LBT` and `CONFIG_32BIT`, and exported ABI-visible context layouts implied by offsets and register widths. Integration role: thread switch/state checkpointing, signal context marshaling, kernel FPU helpers, and userspace fault-safe save/restore. Risks/study notes: correctness depends on exact buffer layout and register packing, especially FCC packing differences on 32-bit vs 64-bit and FCSR TM clearing when `CONFIG_CPU_HAS_LBT`; `_restore_*` functions are marked non-standard stack frames under LBT configs, so unwinding expectations are special.
