# Research: sources/bpf-next/tools/testing/selftests/sched_ext/ddsp_bogus_dsq_fail.bpf.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/ddsp_bogus_dsq_fail.bpf.c`
Purpose: verifies graceful failure when direct vtime dispatch from `ops.select_cpu()` targets a bogus DSQ ID. Key symbols: `ddsp_bogus_dsq_fail_select_cpu()` using `scx_bpf_dsq_insert_vtime(..., 0xcafef00d, ...)`, UEI exit recording. Integration: paired userspace test expects `SCX_EXIT_ERROR`. Study note: comment says fallback to built-in global DSQ is expected, so this probes error handling rather than successful scheduling.
