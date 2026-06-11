# Research: sources/bpf-next/tools/perf/util/memswap.h

Source group: `group-004556-6008f527a1d8`
Grouped report: `Docs/researches/groups/group-004556-6008f527a1d8_research.md`

## `sources/bpf-next/tools/perf/util/memswap.h`
- Purpose: declarations for byte-swap helpers and a small union used for 64-bit/32-bit reinterpretation.
- Important symbols:
  - `union u64_swap`
  - `mem_bswap_64()`, `mem_bswap_32()`
- Dependencies: Linux integer types.
- Integration role: header-only surface for endian-fixup utilities.
- Risks: none in the header itself; `union u64_swap` is only a convenience type.
- Study notes: pair this with call sites that need cross-endian sample decoding or binary tooling compatibility.
