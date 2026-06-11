# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_sk_storage_tracing.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sk_storage_tracing.c`
Broader socket-local-storage tracing test that annotates sockets with PID, state, and comm across listen, connect, accept, retransmit, and checksum events. Important symbols are `sk_stg_map`, `del_sk_stg_map`, `set_task_info()`, and hooks on `inet_sock_set_state`, `inet_csk_listen_start`, `tcp_connect`, `inet_csk_accept`, `tcp_retransmit_synack`, and `tcp_bad_csum`. It integrates as coverage for create/get/delete behavior and read-only lookup on related socket/request-socket paths.
