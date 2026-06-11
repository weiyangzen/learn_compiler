# Research: sources/bpf-next/fs/exfat/nls.c

Source group: `group-003565-90627227a086`
Grouped report: `Docs/researches/groups/group-003565-90627227a086_research.md`

## `sources/bpf-next/fs/exfat/nls.c`
- Purpose: filename encoding conversion, case-folding via the upcase table, name hashing support, and loading/fallback creation of the exFAT upcase table.
- Important symbols: `uni_def_upcase[]` is the built-in compressed default upcase table; `exfat_toupper()` uses `sbi->vol_utbl`; `exfat_utf16_to_nls()`/`exfat_nls_to_utf16()` convert between on-disk UTF-16 and user-visible charset or UTF-8; `exfat_create_upcase_table()` scans the root directory for the on-disk upcase entry and loads it; `exfat_free_upcase_table()` releases it.
- Dependencies: relies on `nls_table`, UTF-8 helpers, raw upcase/volume metadata from directory entries, and checksum helpers from `misc.c`.
- Integration role: name lookup, dentry hashing/comparison, directory iteration, volume-label IOCTLs, and on-disk name creation all depend on this layer.
- Risks/study notes: illegal-name filtering is compatibility-oriented and only rejects ASCII half-width forbidden characters. Characters not representable in the selected NLS are replaced with `_` and mark `NLS_NAME_LOSSY`. The on-disk upcase table is validated by checksum, with fallback to the built-in default table if the disk copy is malformed.
