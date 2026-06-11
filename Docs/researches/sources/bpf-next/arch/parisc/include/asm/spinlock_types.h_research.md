# Research: sources/bpf-next/arch/parisc/include/asm/spinlock_types.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/asm/spinlock_types.h`
Purpose: defines PA-RISC raw spinlock and rwlock storage/layout.

Important symbols/configuration:
- `__ARCH_SPIN_LOCK_UNLOCKED_VAL` is the unlocked word pattern (`0x1a46`).
- `SPINLOCK_BREAK_INSN` encodes `break 6,6`, likely used by low-level lock code.
- `arch_spinlock_t` stores `lock[4]`; unlocked state repeats the same magic value in all slots.
- `arch_rwlock_t` combines `lock_mutex` plus `counter`; comments document the reader/writer encoding.

Dependencies/integration:
- Pure type/header contract for arch lock code and generic locking infrastructure.

Risks/study notes:
- Lock state is ABI-like for assembly/C coordination; changing layout or magic values would break low-level lock code.
- RW lock semantics are encoded numerically, so any implementation must preserve the documented transitions.
