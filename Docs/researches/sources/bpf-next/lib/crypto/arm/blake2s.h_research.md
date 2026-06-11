# Research: sources/bpf-next/lib/crypto/arm/blake2s.h

Source group: `group-003959-4bf73b08888a`
Grouped report: `Docs/researches/groups/group-003959-4bf73b08888a_research.md`

## `sources/bpf-next/lib/crypto/arm/blake2s.h`
Very small header exposing the scalar ARM compression routine. It only declares `blake2s_compress(struct blake2s_ctx *ctx, const u8 *data, size_t nblocks, u32 inc)`, so integration likely comes from generic BLAKE2s code including this header conditionally. There is no dispatch logic here, unlike BLAKE2b. Study note: this file is just ABI surface for the assembly implementation.
