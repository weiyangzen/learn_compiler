# Research: sources/bpf-next/lib/vdso/getrandom.c

Source group: `group-003987-0417c2c8ad09`
Grouped report: `Docs/researches/groups/group-003987-0417c2c8ad09_research.md`

## `sources/bpf-next/lib/vdso/getrandom.c`
Purpose: generic vDSO implementation of `getrandom()` using a userspace fast-key-erasure ChaCha20 design backed by shared kernel RNG metadata. It falls back to the syscall when flags/state/entropy readiness do not allow the vDSO path.

Important symbols/config: `__cvdso_getrandom_data()` is the core routine; `memcpy_and_zero_src()` preserves forward secrecy by zeroing consumed batch bytes; `struct vgetrandom_state` and `struct vdso_rng_data` drive per-thread state and kernel generation tracking. Special probe mode is triggered by `buffer==NULL`, `len==0`, `flags==0`, `opaque_len==~0UL`.

Dependencies/integration: depends on vDSO datapage accessors, arch ChaCha helpers, syscall fallbacks from `<asm/vdso/getrandom.h>`, and mmap contract details exposed through `vgetrandom_opaque_params`. It integrates tightly with kernel RNG reseed generations via shared memory barriers.

Risks/study notes: page-boundary rules for `opaque_state` are strict because droppable pages can be zeroed asynchronously. Reentrancy protection is deliberately limited to same-thread signal interruption; concurrent multi-CPU use of one state object is not safe without external locking.
