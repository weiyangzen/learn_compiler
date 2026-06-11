# Research: sources/bpf-next/arch/s390/include/asm/asm-extable.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/asm-extable.h`
Purpose/role: emits s390 exception-table entries with extra encoded metadata about register operands and operation type. `EX_TYPE_*`, `EX_DATA_*`, `__EX_TABLE`, and the `EX_TABLE_*` convenience macros are the main items.

Dependencies/integration: consumed by low-level fixup code and by inline asm sites across AP, CPU-MF, FPU, DIAG, and fault-handling helpers. Risks/study notes: the macro builds assembler-time register-number validation with `.irp` scans, so incorrect register-string arguments fail assembly rather than silently generating wrong metadata.
