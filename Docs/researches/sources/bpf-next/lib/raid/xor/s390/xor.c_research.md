# Research: sources/bpf-next/lib/raid/xor/s390/xor.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/s390/xor.c`
- s390-specific XOR backend using the `xc` instruction to XOR memory blocks directly, with `exrl` handling sub-256-byte tails.
- `xor_xc_{2..5}` are wrapped into `xor_block_xc`; the implementation processes 256-byte chunks and mutates pointers/byte counts in inline asm. Study note: this backend is unusual because the machine instruction directly encodes the memory XOR operation instead of loading to registers first.
