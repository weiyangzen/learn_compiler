# Research: sources/bpf-next/tools/tracing/rtla/src/utils.h

Source group: `group-004679-6eb209e02bd8`
Grouped report: `Docs/researches/groups/group-004679-6eb209e02bd8_research.md`

## `sources/bpf-next/tools/tracing/rtla/src/utils.h`
- Purpose: declares shared constants, inline helpers, scheduler structures, and utility APIs used across rtla source files.
- Important symbols/config: path and numeric macros (`MAX_PATH`, `MAX_NICE`, `MIN_NICE`, `BUFF_U64_STR_SIZE`), prefix helpers (`str_has_prefix`, `container_of`), aggregation helpers (`update_min/max/sum`), fallback definition of `struct sched_attr`, `enum stack_format`, and result enum (`PASSED`, `ERROR`, `FAILED`).
- Dependencies/integration: forms the ABI between rtla modules and `utils.c`; also provides compile-time libcpupower stubs when `HAVE_LIBCPUPOWER_SUPPORT` is absent.
- Risks/study notes: `container_of` uses GNU `typeof`; inline `update_sum()` assumes caller manages overflow; result enum’s `FAILED` differs from standard `EXIT_FAILURE`, so code must not conflate semantic “threshold hit” with generic process failure.
