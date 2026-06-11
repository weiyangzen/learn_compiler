# Research: sources/bpf-next/arch/powerpc/include/asm/qspinlock_types.h

Source group: `group-000815-9a6350878ba7`
Grouped report: `Docs/researches/groups/group-000815-9a6350878ba7_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/qspinlock_types.h`
Purpose: PowerPC-specific `arch_spinlock_t` layout and qspinlock bitfield definitions.

Important symbols/configuration: `struct qspinlock` with endian-dependent `locked` placement inside a 32-bit word, `_Q_*` offset/bit/mask definitions, and `__ARCH_SPIN_LOCK_UNLOCKED`.

Dependencies: Linux basic types and PowerPC byte order.

Integration role: defines the exact packed representation consumed by `qspinlock.h` fast paths and any generic queued-spinlock code that manipulates encoded owner/tail bits.

Risks: compile-time CPU-count limits are enforced with `#error`; bit allocations are architecture ABI for lock algorithms, so any change would ripple through asm/C fast paths.

Study notes: lock word contains more than a simple locked bit: owner CPU, “sleepy”, “must queue”, and tail CPU fields all live in the same 32-bit value.
