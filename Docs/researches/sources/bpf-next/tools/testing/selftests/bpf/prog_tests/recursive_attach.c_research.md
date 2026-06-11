# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/recursive_attach.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/recursive_attach.c`
- Purpose: tests rejection of recursive tracing-program attachment chains, reattach edge cases, and repeated attach/detach stress.
- Key symbols/config: `test_recursive_fentry_chain()` creates target plus two tracing skeletons and sets attach targets with `bpf_program__set_attach_target()`; second load must fail. `test_fentry_attach_btf_presence()` exercises reattach after manual `bpf_link_create()`. `test_fentry_attach_stress()` loops 1000 open/load/attach/destroy cycles while another thread runs the target.
- Dependencies/integration: `fentry_recursive.skel.h`, `fentry_recursive_target.skel.h`, low-level link creation, pthreads, test-run against target program FD.
- Risks/study notes: targets subtle trampoline/attach metadata lifetime rules; good file for studying tracing attach invariants under load and detach.
