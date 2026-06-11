# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bad_struct_ops.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bad_struct_ops.c`
Negative struct_ops fixture: defines two `BPF_PROG` callbacks (`test_1`, `test_2`) and two `.struct_ops.link` instances, `testmod_1` for `struct bpf_testmod_ops` and `testmod_2` for `struct bpf_testmod_ops2`. Depends on `vmlinux.h`, libbpf helper headers, and `bpf_testmod.h`; role is loader/verifier coverage for struct_ops map/type mismatches, with risk concentrated in attachment metadata rather than runtime logic.
