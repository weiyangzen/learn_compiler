# Research: sources/bpf-next/fs/ramfs/file-nommu.c

Source group: `group-003655-eccf9116b28f`
Grouped report: `Docs/researches/groups/group-003655-eccf9116b28f_research.md`

## `sources/bpf-next/fs/ramfs/file-nommu.c`
- **Purpose:** NOMMU-specific ramfs file and mmap support, including contiguous-page expansion for shared mappings and custom resize behavior.
- **Important symbols/config:** `ramfs_file_operations` adds `mmap_capabilities`, `ramfs_nommu_mmap_prepare`, and custom `get_unmapped_area`; custom setattr path `ramfs_nommu_setattr`; page preallocation helper `ramfs_nommu_expand_for_mapping`.
- **Dependencies:** Uses NOMMU VM helpers, page cache insertion, folio batch scanning, and generic file IO/splice helpers.
- **Integration role:** Replaces the MMU file-ops path under `!CONFIG_MMU`; enables shared mapping semantics by materializing contiguous pages inside the inode mapping.
- **Risks:** Manual high-order allocation and page-cache population are fragile under memory pressure. `ramfs_nommu_get_unmapped_area()` requires physically contiguous folios and returns `-ENOSYS` if mapping constraints are not met. Resize semantics differ from generic truncate and must avoid cutting off shared mappings.
- **Study notes:** The most important path is size growth from zero: it assumes truncate-to-size may be preparing a shared mmap and allocates backing pages eagerly.
