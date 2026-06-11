# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/recvmsg_unix_prog.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/recvmsg_unix_prog.c`
Purpose: Unix-domain recvmsg address rewrite using kernel sock-addr context accessors. `recvmsg_unix_prog()` uses `bpf_cast_to_kern_ctx`, `bpf_sock_addr_set_sun_path()`, checks `uaddrlen`, casts `uaddr` back to `sockaddr_un`, and `memcmp`s the resulting path. Dependencies are `bpf_kfuncs.h` kernel-context helpers; risk is strict dependence on correct kernel-context layout/cast support.
