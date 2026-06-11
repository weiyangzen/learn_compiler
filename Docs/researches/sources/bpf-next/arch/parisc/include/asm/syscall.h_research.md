# Research: sources/bpf-next/arch/parisc/include/asm/syscall.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/asm/syscall.h`
Purpose: PA-RISC syscall register mapping helpers for tracing/audit/seccomp and generic syscall code.

Important symbols/configuration:
- Syscall number is in `regs->gr[20]`.
- Arguments map from `gr[26]..gr[21]` in reverse array order.
- Return/error is in `gr[28]`.
- `syscall_get_arch()` selects `AUDIT_ARCH_PARISC` vs `AUDIT_ARCH_PARISC64` depending on compat state.

Dependencies/integration:
- Depends on `struct pt_regs`, audit constants, compat helpers, `IS_ERR_VALUE`.
- Feeds generic syscall tracing/audit code.

Risks/study notes:
- Register numbering is architecture ABI contract.
- `syscall_rollback()` is a no-op here; retry/rollback semantics are not implemented in arch code.
