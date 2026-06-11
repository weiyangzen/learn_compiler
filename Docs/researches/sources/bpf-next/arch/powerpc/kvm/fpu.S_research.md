# Research: sources/bpf-next/arch/powerpc/kvm/fpu.S

Source group: `group-000832-22cbe89061ed`
Grouped report: `Docs/researches/groups/group-000832-22cbe89061ed_research.md`

## `sources/bpf-next/arch/powerpc/kvm/fpu.S`
- Purpose: kernel-side helper stubs that execute PowerPC floating-point operations on provided operands/FPSCR/CR buffers, likely for emulation of FP instructions without open-coding each operation in C.
- Important symbols/config: macro families `FPS_*` generate single-precision helpers, `FPD_*` generate double-precision helpers, and `kvm_cvt_fd`/`kvm_cvt_df` do format conversion. Helpers explicitly load/store FPSCR via `mffs` and `MTFSF_L`.
- Dependencies: pure assembly depends on ABI register conventions and PowerPC FP instruction set; linked consumers are not shown here.
- Integration role: provides reusable binary-tooling-like execution shims for FP emulation support.
- Risks: ABI is implicit in comments and symbol naming; callers must pass correctly typed buffers. These routines also modify CR/FPSCR state intentionally, so misuse would be hard to debug.
- Study notes: separate the “single result only” helpers from the double/CR-aware helpers; the latter preserve CR updates from compare/classify instructions.
