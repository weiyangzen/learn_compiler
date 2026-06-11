# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_struct_ops_assoc.c

Source group: `group-004588-2d7aae2a85ac`
Grouped report: `Docs/researches/groups/group-004588-2d7aae2a85ac_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_struct_ops_assoc.c`
- Purpose: validates program-to-struct_ops association rules, reuse across maps, and lifetime behavior when callbacks are invoked directly and from timers.
- Key symbols: `bpf_program__assoc_struct_ops()`, struct_ops maps `st_ops_map_{a,b}`, syscall/tracing programs, and timer observability via `timer_cb_run`, `timer_test_1_ret`, `timer_ns`.
- Execution path: first subtest asserts valid and invalid manual associations before attach, then triggers both tracing- and test-run-based callback execution. Reuse subtest checks parallel associations across two maps. Timer subtests verify callback invocation while references exist and after userspace drops the struct_ops map reference.
- Dependencies/integration: relies on three separate skeletons and kernel kfuncs invoked by BPF-side syscall programs.
- Risks/study notes: `st_ops_assoc_in_timer_no_uref` intentionally closes program/map FDs after attach to test deferred timer behavior; busy-waits on `READ_ONCE(...timer_cb_run)`.
