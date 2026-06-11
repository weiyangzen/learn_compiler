# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bind6_prog.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bind6_prog.c`
IPv6 counterpart to `bind4_prog.c`: validates a fixed 128-bit destination, checks narrow loads across `ctx->user_ip6[]`, exercises identical socket-option paths, and rewrites the bind address/port. Integration role is IPv6 bind hook coverage; notable risk is strong coupling to expected test addresses and interface names.
