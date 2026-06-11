# Research: sources/bpf-next/fs/hpfs/name.c

Source group: `group-003593-08727bca860e`
Grouped report: `Docs/researches/groups/group-003593-08727bca860e_research.md`

## `sources/bpf-next/fs/hpfs/name.c`
- Purpose: HPFS filename validation, normalization, case mapping, comparison, and long-name classification.
- Important symbols: `hpfs_chk_name()`, `hpfs_translate_name()`, `hpfs_compare_names()`, `hpfs_is_name_long()`, `hpfs_adjust_length()`, and `hpfs_upcase()`.
- Dependencies: code-page table loaded into `hpfs_sb_info::sb_cp_table`.
- Integration role: shared naming policy used by dcache ops, lookup, create, rename, and directory display.
- Risks/study notes: trailing dots/spaces are stripped to mimic OS/2 behavior. `hpfs_is_name_long()` contains DOS-compatibility heuristics and a suspicious `no_dos_char(name[i])` use inside the extension loop, worth revisiting when auditing name classification.
