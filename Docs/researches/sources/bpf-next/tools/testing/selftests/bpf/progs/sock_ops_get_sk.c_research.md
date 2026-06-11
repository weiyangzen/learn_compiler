# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/sock_ops_get_sk.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sock_ops_get_sk.c`
Purpose: regression test for `SOCK_OPS_GET_SK()`/`SOCK_OPS_GET_FIELD()` context-conversion when destination and source registers alias. The three naked sockops programs encode same-register and different-register cases and set global bug/null flags depending on whether `is_fullsock==0` correctly zeroes the loaded register. Study note: the file is really about JIT/verifier-emitted access sequences, not socket logic.
