# Research: sources/bpf-next/drivers/remoteproc/remoteproc_coredump.c

Source group: `group-003137-195cb0233001`
Grouped report: `Docs/researches/groups/group-003137-195cb0233001_research.md`

## `sources/bpf-next/drivers/remoteproc/remoteproc_coredump.c`
- Implements remoteproc coredump assembly and export through `devcoredump`, including segment registration, ELF header generation, and two dump modes: buffered (`RPROC_COREDUMP_ENABLED`) and inline/streamed (`RPROC_COREDUMP_INLINE`).
- Important symbols: `rproc_coredump_add_segment()`, `rproc_coredump_add_custom_segment()`, `rproc_coredump_set_elf_info()`, `rproc_coredump()`, and `rproc_coredump_using_sections()`. `rproc_copy_segment()` is the common DA→memory extraction path and honors custom dump callbacks.
- Dependencies: `remoteproc_elf_helpers.h` for class-agnostic ELF field writes, `devcoredump` APIs, completion/wait logic, and `rproc_da_to_va()` from core for default segment reads.
- Integration role: called via `rproc->ops->coredump` during recovery; platform drivers pre-register dump segments and optionally section names (`segment->priv`) before crashes.
- Risks: inline mode blocks recovery until userspace reads or timeout cleanup happens; `rproc_coredump_using_sections()` assumes `segment->priv` is a valid string for every section; failed `rproc_da_to_va()` silently fills output with `0xff`, preserving dump shape but hiding source errors from consumers.
- Study notes: compare program-header mode vs section-header mode; the former is more generic, the latter depends on named sections and is closer to “annotated memory regions”.
