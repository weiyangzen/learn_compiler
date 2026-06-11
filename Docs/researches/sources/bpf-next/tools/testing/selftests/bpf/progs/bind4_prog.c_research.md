# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bind4_prog.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bind4_prog.c`
IPv4 cgroup bind hook test that validates expected address/port, checks byte/word narrow-load behavior via `load_byte`/`load_word`, exercises socket options (`SO_BINDTODEVICE`, `SO_MARK`, `SO_PRIORITY`, `SO_REUSEPORT`), then rewrites bind target. Depends on `bind_prog.h` and getsockopt/setsockopt helpers; role is ABI/verifier coverage for bind4 hooks, with risk centered on exact test-environment socket/device setup.
