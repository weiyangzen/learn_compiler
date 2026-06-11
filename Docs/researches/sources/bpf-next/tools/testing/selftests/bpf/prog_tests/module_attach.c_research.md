# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/module_attach.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/module_attach.c`
- Purpose: tests attaching many tracing/raw-tracepoint programs to a kernel module (`bpf_testmod`), including writable raw tracepoints and detach/unload interactions.
- Important symbols/config: `read_tests[]` and `detach_tests[]`; `test_module_attach_prog()` selectively autoloads one program, optionally overrides attach target, loads/attaches, triggers module read/write helpers, and checks `.bss->sz`/`retval`; `test_module_attach_writable()` validates writable raw-tp input/output mutation; `test_module_attach_detach()` ensures link attachment holds a module reference preventing unload.
- Dependencies/integration: depends on `test_module_attach.skel.h`, `testing_helpers.h`, and the `bpf_testmod` kernel module plus its exported test file/helper functions.
- Risks/study notes: environment-dependent on `bpf_testmod`; good study target for module-BTF attach targets and how link lifetime pins module residency.
