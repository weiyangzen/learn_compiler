# Research: sources/bpf-next/fs/hpfs/hpfs.h

Source group: `group-003593-08727bca860e`
Grouped report: `Docs/researches/groups/group-003593-08727bca860e_research.md`

## `sources/bpf-next/fs/hpfs/hpfs.h`
- Purpose: on-disk HPFS format definitions and layout commentary.
- Important symbols: boot/super/spare block structs, code-page structures, directory-node and dirent layouts, allocation B+ tree structs (`bplus_header`, `fnode`, `anode`), and EA structures/flags.
- Dependencies: endian types and kernel helpers/macros such as `container_of`, `DECLARE_FLEX_ARRAY`, `static_assert`.
- Integration role: authoritative schema used by all HPFS implementation files to parse and mutate disk data.
- Risks/study notes: many bitfields are endian-dependent and guarded with `#ifdef __LITTLE_ENDIAN` / `__BIG_ENDIAN`. The comments make clear parts of the format are partially reverse-engineered; unsupported ACL/HPFS386 fields appear in structures but are not fully implemented.
