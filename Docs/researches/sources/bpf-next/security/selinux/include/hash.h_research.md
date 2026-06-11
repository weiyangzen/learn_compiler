# Research: sources/bpf-next/security/selinux/include/hash.h

Source group: `group-004200-b9ec141445a4`
Grouped report: `Docs/researches/groups/group-004200-b9ec141445a4_research.md`

## `sources/bpf-next/security/selinux/include/hash.h`
- Purpose: tiny inline hash helper for AVC-style keying, based on MurmurHash3 mixing.
- Important symbols: `av_hash(key1, key2, key3, mask)`.
- Dependencies: `u32` availability from inclusion context.
- Integration role: reusable low-level primitive for cache-table indexing.
- Risks: caller must supply an appropriate bitmask-sized table; quality depends on mask design rather than modulo arithmetic.
- Study notes: the function is compact enough to audit directly; it mixes exactly three 32-bit inputs.
