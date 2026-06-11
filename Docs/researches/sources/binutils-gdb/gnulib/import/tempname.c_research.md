# Research: sources/binutils-gdb/gnulib/import/tempname.c

Source group: `group-000427-d99e967463ee`
Grouped report: `Docs/researches/groups/group-000427-d99e967463ee_research.md`

## `sources/binutils-gdb/gnulib/import/tempname.c`
- Purpose: implements secure-ish temporary name generation, temp file/dir creation, and libc-compatible helpers like `__gen_tempname`.
- Important symbols/configuration: `random_bits`, `gen_tempname_len`, `try_tempname_len`, `try_file`, `try_dir`, `try_nocreate`; constants `BASE_62_DIGITS`, `ATTEMPTS_MIN`, `TMP_MAX`, `GT_*`.
- Dependencies/integration: uses `getrandom` when available, falls back to an LCG mixed with `CLOCK_MONOTONIC` nanoseconds; integrates with `open`, `mkdir`, `lstat`, `stat`, and conditional glibc-private names.
- Risks/study notes: `GT_NOCREATE` is explicitly less secure because it only checks nonexistence; correctness/security hinge on callers using create-with-`O_EXCL` paths for real temp objects, not merely name reservation.
