# Research: sources/bpf-next/include/linux/cmpxchg-emu.h

Source group: `group-003749-32ab4c95c5e5`
Grouped report: `Docs/researches/groups/group-003749-32ab4c95c5e5_research.md`

## `sources/bpf-next/include/linux/cmpxchg-emu.h`
- Purpose: declaration for emulated small-width compare-and-exchange on architectures lacking native byte/halfword cmpxchg.
- Important symbols/configuration: `cmpxchg_emu_u8(volatile u8 *p, uintptr_t old, uintptr_t new)`.
- Dependencies: relies on `u8` and `uintptr_t`; the comment says the implementation is built on 4-byte cmpxchg.
- Integration role: architecture-independent code can call a uniform helper when sub-word atomic compare-exchange must be synthesized.
- Risks: only the `u8` entrypoint is declared here despite the comment mentioning 1-byte and 2-byte operations; that mismatch is worth checking in implementation/users.
- Study notes: because this is an atomic primitive, memory-ordering semantics live in the implementation, not visible here.
