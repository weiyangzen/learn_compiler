# Research: sources/binutils-gdb/gprof/bb_exit_func.c

Source group: `group-000452-5e11807be698`
Grouped report: `Docs/researches/groups/group-000452-5e11807be698_research.md`

## `sources/binutils-gdb/gprof/bb_exit_func.c`
- Purpose: runtime-side writer that dumps compiler-inserted basic-block counters from the `__bb_head` linked list into `gmon.out` or `gmon.cnt`.
- Important symbols/config: local `struct bb`, global `__bb_head`, function `__bb_exit_func`, conditional output name via `GEN_GMON_CNT_FILE`, and `GMON_VERSION`/`GMON_TAG_BB_COUNT`.
- Dependencies/integration: includes `bfd.h` and `gmon_out.h`; writes a `gmon_hdr` followed by tagged count records so offline `gprof` can merge/process them.
- Risks/study notes: raw `fwrite` of native integer/pointer-sized fields makes this format ABI-sensitive; no endian conversion is done here; intended for environments where normal `mcleanup()` output omits basic-block data.
