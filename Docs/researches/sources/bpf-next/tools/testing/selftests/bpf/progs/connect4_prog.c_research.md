# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/connect4_prog.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/connect4_prog.c`
Purpose: full IPv4 cgroup connect hook test for bind, destination rewrite, socket lookup, sockopts, and deny behavior. Key pieces are rewrite constants, weak/noinline `do_bind()`, helper routines `verify_cc()`, `set_cc()`, `bind_to_device()`, `set_keepalive()`, `set_notsent_lowat()`, and entrypoints `connect_v4_prog()`/`connect_v4_deny_prog()`; dependencies are cgroup sock_addr helpers plus TCP/SOL socket constants, and the main risk is broad helper coupling with many early-fail paths that encode expected kernel behavior rather than generic policy logic.
