# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/btf_type_tag_user.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf_type_tag_user.c`
User-pointer type-tag test using testmod fentry hooks and `__sys_getsockname` to read a user `sockaddr`/length. Role is validating BTF typing for user-address-space pointers as exposed to tracing programs.
