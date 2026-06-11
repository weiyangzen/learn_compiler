# Research: sources/bpf-next/fs/ntfs3/lib/decompress_common.c

Source group: `group-003636-560543c4ae5d`
Grouped report: `Docs/researches/groups/group-003636-560543c4ae5d_research.md`

## `sources/bpf-next/fs/ntfs3/lib/decompress_common.c`
- Purpose: shared canonical-Huffman decode-table builder used by both XPRESS and LZX decompressors.
- Main symbol: `make_huffman_decode_table()` validates codeword lengths, detects oversubscribed/incomplete codes, sorts symbols canonically by length and value, fills direct-lookup entries, and builds overflow binary trees for long codewords.
- Important constraints: supports up to 2048 symbols, `table_bits <= 13`, `max_codeword_len <= 23`; output table layout packs short-code entries as `len<<11 | sym`, while tree/internal nodes use high bits `0xC000`.
- Dependencies/integration: exported to `xpress_decompress.c` and `lzx_decompress.c`; relies on temporary `working_space` passed by caller rather than allocating.
- Risks: callers must size `decode_table` and `working_space` exactly as documented; incomplete but fully empty codes are accepted deliberately for LZX/XPRESS compatibility.
- Study notes: understanding this function explains the encoding assumptions behind `read_huffsym()` in the header.
