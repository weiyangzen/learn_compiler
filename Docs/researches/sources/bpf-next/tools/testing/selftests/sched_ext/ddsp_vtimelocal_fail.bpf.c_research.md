# Research: sources/bpf-next/tools/testing/selftests/sched_ext/ddsp_vtimelocal_fail.bpf.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/ddsp_vtimelocal_fail.bpf.c`
Purpose: verifies that vtime dispatching directly to built-in local DSQ from `ops.select_cpu()` is rejected. Key symbol: `ddsp_vtimelocal_fail_select_cpu()` calls `scx_bpf_dsq_insert_vtime(p, SCX_DSQ_LOCAL, ...)` after idle CPU pick. Integration: exit is recorded through UEI for userspace inspection. Study note: complementary to bogus-DSQ test, but here the invalidity is DSQ class, not DSQ existence.
