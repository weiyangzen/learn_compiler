# Research: sources/elfutils/libdw/dwarf_getcfi_elf.c

Source group: `group-004710-886141200b86`
Grouped report: `Docs/researches/groups/group-004710-886141200b86_research.md`

## `sources/elfutils/libdw/dwarf_getcfi_elf.c`
Constructs CFI directly from ELF `.eh_frame` / `.eh_frame_hdr` data, using sections when available and PT_GNU_EH_FRAME as fallback. Key functions are `allocate_cfi`, `parse_eh_frame_hdr`, `getcfi_scn_eh_frame`, and `getcfi_gnu_eh_frame`; dependencies include `encoded-value.h`, program headers, raw chunks, and `.eh_frame_hdr` table encodings. Integration-wise this enables unwind info without a full DWARF handle; risks are header validation, search-table size math, and mismatches between hdr-advertised and actual `.eh_frame` addresses.
