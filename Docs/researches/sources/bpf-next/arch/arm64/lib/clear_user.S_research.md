# Research: sources/bpf-next/arch/arm64/lib/clear_user.S

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/lib/clear_user.S`
Implements `__arch_clear_user()` for fault-tolerant zeroing of user memory, returning bytes not cleared. It uses MOPS if available, otherwise size-tiered `sttr*` stores guarded by user-access exception fixups from `asm-uaccess.h`; integration is with generic uaccess clearing semantics. Key risk is subtle fixup math in labels `6f`-`9f`, which reconstruct the residual byte count after partial faults.
