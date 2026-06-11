# Research: sources/bpf-next/arch/x86/kvm/svm/svm_ops.h

Source group: `group-000940-000111e57ea0`
Grouped report: `Docs/researches/groups/group-000940-000111e57ea0_research.md`

## `sources/bpf-next/arch/x86/kvm/svm/svm_ops.h`
- Purpose: very small wrapper layer around raw SVM instructions used by C code.
- Important symbols: `svm_asm`, `svm_asm1`, `svm_asm2`, plus inline wrappers `clgi()`, `stgi()`, `invlpga()`, and `vmsave()`. These use `asm goto` with exception-table fixups and call `kvm_spurious_fault()` on fault.
- Dependencies: x86 assembly support macros, exception-table machinery, and `x86.h` for `kvm_spurious_fault()`.
- Integration role: these wrappers are the C-visible ABI for privileged SVM instructions. `svm.c` uses them for GIF control, ASID-targeted TLB invalidation, and saving host state.
- Risks: this is low-volume but high-sensitivity code. Address operands use `unsigned long` because SVM instructions consume natural-width pieces of physical addresses; getting width semantics wrong would break VMLOAD/VMSAVE/INVLPGA on some modes. Fault handling is deliberately non-local via extable.
- Study notes: this header matters because it defines which SVM instructions are used from C versus the deeper entry/exit path in `vmenter.S`.
