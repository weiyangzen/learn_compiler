# Research: sources/bpf-next/kernel/futex/Makefile

Source group: `group-003914-ecf58faf978d`
Grouped report: `Docs/researches/groups/group-003914-ecf58faf978d_research.md`

## `sources/bpf-next/kernel/futex/Makefile`
- Purpose: build manifest for the futex subsystem objects.
- Important symbols/config: `CONTEXT_ANALYSIS := y` and object list `core.o syscalls.o pi.o requeue.o waitwake.o`.
- Dependencies: standard kbuild aggregation; this file declares the source partitioning of futex internals.
- Integration role: shows subsystem decomposition: hashing/keying in `core.o`, syscall entry and futex2 in `syscalls.o`, PI in `pi.o`, requeue logic in `requeue.o`, and generic wait/wake paths in `waitwake.o`.
- Risks: no logic here, but build membership matters; missing an object would silently drop major futex functionality.
- Study notes: use this file as the map for reading order; `futex.h` plus these five `.o` files are the visible subsystem surface in this prompt.
