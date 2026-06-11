# Research: sources/bpf-next/arch/loongarch/lib/unaligned.S

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/lib/unaligned.S`
- Purpose: software fallback for unaligned reads and writes of up to word-sized values.
- Important symbols: `unaligned_read()` reconstructs a value byte-by-byte, with optional sign extension behavior via `a3`; `unaligned_write()` emits bytes sequentially.
- Dependencies/integration: exception tables return `-EFAULT` on bad accesses; likely used by unaligned trap handlers or emulation paths.
- Risks: zero-length requests are treated as `-EFAULT`, not a no-op; sign/unsigned load distinction is only applied to the first loaded byte then shifted into position.
- Study notes: return value is `0` on success and negative on fault, unlike the residual-byte convention of user-copy routines.
