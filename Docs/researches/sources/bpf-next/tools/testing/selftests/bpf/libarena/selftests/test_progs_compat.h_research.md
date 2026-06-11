# Research: sources/bpf-next/tools/testing/selftests/bpf/libarena/selftests/test_progs_compat.h

Source group: `group-004577-5767d2d0caf8`
Grouped report: `Docs/researches/groups/group-004577-5767d2d0caf8_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/libarena/selftests/test_progs_compat.h`
Compatibility macros bridging libarena BPF tests with the main `test_progs` infrastructure. It defines `__stderr` and `__stderr_unpriv` via BTF declaration tags, using `__COUNTER__` to keep tags unique. Integration role is purely metadata: it lets standalone BPF objects encode expected stderr patterns without direct harness coupling. Risk is harness-format dependency: if `test_progs` changes tag parsing, these annotations stop working.
