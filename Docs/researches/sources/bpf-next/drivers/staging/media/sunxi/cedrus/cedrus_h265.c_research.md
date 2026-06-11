# Research: sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_h265.c

Source group: `group-003340-05c19c960dd2`
Grouped report: `Docs/researches/groups/group-003340-05c19c960dd2_research.md`

## `sources/bpf-next/drivers/staging/media/sunxi/cedrus/cedrus_h265.c`
Programs HEVC decode: SRAM frame-info/reference/pred-weight tables, tile and entry-point handling, slice-header register encoding, bitstream skip/show logic, 10-bit extra output sizing, and per-buffer MV-col plus per-context neighbor/entry-point allocations. Key symbols include fixed side-buffer sizes, `cedrus_h265_2bit_size`, low-delay detection, and the explicit requirement that `num_entry_point_offsets` match the controls array length. Risks are hardware-derived magic buffer sizes, strict dependence on `data_byte_offset` semantics and padding-bit parsing, and extra complexity for tiles/WPP/10-bit paths where buffer size or addressing mistakes would be fatal.
