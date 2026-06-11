# Research: sources/bpf-next/lib/cmpxchg-emu.c

Source group: `group-003957-323807b0831a`
Grouped report: `Docs/researches/groups/group-003957-323807b0831a_research.md`

## `sources/bpf-next/lib/cmpxchg-emu.c`
- Purpose: emulate 1-byte `cmpxchg` using aligned 4-byte `cmpxchg`.
- Important symbols: `cmpxchg_emu_u8()`, `union u8_32`.
- Dependencies/config: uses `READ_ONCE`, generic `cmpxchg`, instrumentation hook `instrument_atomic_read_write`, and `data_race()`.
- Integration role: fallback for architectures without native byte-sized compare-exchange.
- Risks: assumes aligned 32-bit access to surrounding word is valid; contends on the whole 32-bit lane; correctness depends on surrounding byte not spanning protection/device constraints.
- Study notes: algorithm reads full word, edits one byte, retries until 32-bit cmpxchg succeeds or observed byte mismatches `old`.
