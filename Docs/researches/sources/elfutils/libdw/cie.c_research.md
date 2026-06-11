# Research: sources/elfutils/libdw/cie.c

Source group: `group-004709-a20ba873e667`
Grouped report: `Docs/researches/groups/group-004709-a20ba873e667_research.md`

## `sources/elfutils/libdw/cie.c`
- Purpose: caches and decodes Common Information Entries used by frame unwinding.
- Important symbols: `compare_cie`, `intern_new_cie`, `__libdw_find_cie`, `__libdw_intern_cie`.
- Dependencies: `cfi.h`, `encoded-value.h`, `eu-search.h`, `dwarf_next_cfi` entry parsing.
- Integration role: turns public `Dwarf_CIE` parse results into persistent internal `struct dwarf_cie` records stored in `cache->cie_tree`.
- Risks: augmentation parsing is permissive only when `z` is present; unsupported/unknown augmentation without sizing aborts the CIE; absolute-pointer encodings are canonicalized by host ELF class assumptions.
- Study notes: augmentation handling here decides FDE address encoding, LSDA encoding, signal-frame marking, and whether FDE augmentation data is self-sized.
