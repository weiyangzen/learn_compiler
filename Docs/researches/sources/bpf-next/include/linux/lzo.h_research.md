# Research: sources/bpf-next/include/linux/lzo.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/lzo.h`
- Purpose: kernel-facing subset of the LZO compression API.
- Important symbols: workmem sizes, `lzo1x_worst_compress`, compression functions (`lzo1x_1_compress`, `_safe`, `lzorle1x_*`), `lzo1x_decompress_safe`, and negative error-code constants.
- Dependencies/integration: simple function prototypes used by subsystems wanting fast compression with explicit workspace management.
- Risks/study notes: caller must provide exact workmem size; “safe” compress variants bound output but still require correct `dst_len` handling.
