# Research: sources/binutils-gdb/gdb/syscalls/update-linux.sh

Source group: `group-000364-5bc7f47b5537`
Grouped report: `Docs/researches/groups/group-000364-5bc7f47b5537_research.md`

## `sources/binutils-gdb/gdb/syscalls/update-linux.sh`
- Purpose: fallback Linux generator for arches where syscall numbers come from installed kernel headers instead of a `syscall.tbl`.
- Important symbols/configuration: takes an output file plus optional compiler flags, sets a special copyright start year for `aarch64` and `riscv`, preprocesses `#include <asm/unistd.h>` with `gcc -E -dD`, extracts `__NR_` and `__NR3264_` macros, and emits `<syscall name="..." number="..."/>`.
- Dependencies/integration/risks/study notes: depends on `gcc` and correct include-path arguments from the caller; macro-alias handling is minimal and header-style-sensitive, so unexpected macro indirection or header changes can introduce duplicates or omissions.
