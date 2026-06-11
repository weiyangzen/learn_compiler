# Research: sources/bpf-next/fs/fat/namei_vfat.c

Source group: `group-003583-a578be380ba5`
Grouped report: `Docs/researches/groups/group-003583-a578be380ba5_research.md`

## `sources/bpf-next/fs/fat/namei_vfat.c`
- Purpose: VFAT long-name aware pathname handling, dentry validation/comparison, shortname alias generation, and VFAT-specific create/rename/delete directory operations.
- Important symbols: `vfat_revalidate*()` manage negative-dentry validity using inode iversion; `vfat_hash/hashi` and `vfat_cmp/cmpi` implement case-sensitive or case-insensitive dentry behavior; `vfat_create_shortname()` derives unique 8.3 aliases; `xlate_to_uni()` and `vfat_build_slots()` create LFN slot chains plus short entry; `vfat_rename()` and `vfat_rename_exchange()` handle normal and exchange renames.
- Dependencies: relies on `dir.c` for slot allocation/search/removal, `fat_checksum()` for LFN alias checksum, NLS conversion tables from mount state, and inode attach/detach/writeback from `inode.c`.
- Integration role: this is the VFAT policy layer used when mounting `"vfat"`. It decides case-sensitivity behavior, longname encoding, alias collision resolution, and rename semantics layered on the shared FAT directory engine.
- Risks: name conversion mixes UTF-8 or NLS paths with escape-sequence handling; alias generation uses heuristics and randomized suffix fallback, so behavior depends on directory contents and jiffies; rename/exchange has nontrivial rollback paths if `..` updates or inode-position sync fails.
- Study notes: the separation between longname storage and shortname alias is central. Even “short-looking” names may still require LFN slots depending on case or character set rules.
