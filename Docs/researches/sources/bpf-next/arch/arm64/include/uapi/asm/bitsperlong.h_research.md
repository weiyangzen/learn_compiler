# Research: sources/bpf-next/arch/arm64/include/uapi/asm/bitsperlong.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/uapi/asm/bitsperlong.h`
Purpose: UAPI word-size selection with compat-vDSO exception.

Important symbols/configuration: sets `__BITS_PER_LONG` to 32 only for `__KERNEL__ && !__aarch64__`, otherwise 64, then includes generic helpers.

Dependencies/integration: shared by kernel/UAPI consumers and compat vDSO builds.

Risks/study notes: the special case exists specifically so compat vDSO code sees 32-bit long semantics.
