# Research: sources/bpf-next/arch/xtensa/kernel/vectors.S

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/kernel/vectors.S`
- Purpose: primary assembly exception vectors, double-exception logic, interrupt-level vectors, and window overflow/underflow handlers.
- Key symbols/config: `_UserExceptionVector`, `_KernelExceptionVector`, `_DoubleExceptionVector`, `_DebugInterruptVector`, `_LevelNInterruptVector`, and window handlers define the hardware entrypoints. The code uses two-level dispatch through per-CPU `exc_table`, plus `EXC_TABLE_FIXUP` for critical-section double-exception recovery.
- Dependencies/integration: linked/placed by `vmlinux.lds.S`; handler targets are initialized by `trap_init()`; stack frame layout matches `pt_regs` consumers in C.
- Risks/study notes: this is the most architecture-sensitive file in the set. Double-exception/window-overflow restart paths are especially subtle, and comments explain invariants that later C code silently depends on.
