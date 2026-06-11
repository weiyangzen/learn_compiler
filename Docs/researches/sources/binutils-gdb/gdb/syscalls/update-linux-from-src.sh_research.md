# Research: sources/binutils-gdb/gdb/syscalls/update-linux-from-src.sh

Source group: `group-000364-5bc7f47b5537`
Grouped report: `Docs/researches/groups/group-000364-5bc7f47b5537_research.md`

## `sources/binutils-gdb/gdb/syscalls/update-linux-from-src.sh`
- Purpose: main Linux syscall XML regeneration driver for all `*.xml.in` files in the directory.
- Important symbols/configuration: `parse_args` validates the kernel tree; `gen_from_kernel_headers` handles arches without `syscall.tbl` via `headers_install` plus `update-linux.sh`; `one` parses syscall tables, filters selected ABIs, adds ARM private syscalls, skips `reserved*`/`unused*`, and renames conflicting removed entries to `old...`; `regen` maps filenames to kernel table paths, ABI selectors, offsets, and start years.
- Dependencies/integration/risks/study notes: Bash-specific (`local`, arrays, `shopt -s extglob`, process substitution) and GNU-tooling-heavy (`sort -V`, `gensub` in `awk`); strongly tied to Linux tree layout and hardcoded arch knowledge, so new table formats or new arch rules require script updates.
