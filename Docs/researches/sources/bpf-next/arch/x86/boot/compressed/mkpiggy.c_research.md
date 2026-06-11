# Research: sources/bpf-next/arch/x86/boot/compressed/mkpiggy.c

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/compressed/mkpiggy.c`
Host-side build helper that reads the compressed kernel blob, extracts the final 4-byte little-endian uncompressed size trailer via `get_unaligned_le32()`, and prints assembly defining `input_data`, `z_input_len`, and `z_output_len`. It depends only on libc plus `tools/le_byteshift.h`, and its output feeds the compressed boot image linker path; risk is simple but important: it assumes the blob format ends with that 32-bit size and does almost no format validation beyond file I/O.
