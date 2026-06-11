# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/connect_unix_prog.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/connect_unix_prog.c`
Purpose: UNIX-domain cgroup connect rewrite test using kernel-context-only sun_path mutation. Important symbols are `SERVUN_REWRITE_ADDRESS` and `connect_unix_prog()`/`connect_unix_deny_prog()`; dependencies include `bpf_cast_to_kern_ctx()`, `bpf_sock_addr_set_sun_path()`, CO-RE casting, and `sockaddr_un` layout, with risk concentrated in exact `uaddrlen`/path verification and abstract-socket string handling.
