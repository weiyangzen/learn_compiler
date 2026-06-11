# Research: sources/bpf-next/tools/testing/selftests/net/tcp_fastopen_backup_key.c

Source group: `group-004655-6b62a63de3f6`
Grouped report: `Docs/researches/groups/group-004655-6b62a63de3f6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tcp_fastopen_backup_key.c`
- Purpose: stress-tests TCP Fast Open key rotation across a `SO_REUSEPORT` listener set, verifying that backup-key and primary-key swaps do not cause passive cookie failures.
- Important symbols/config: `N_LISTEN = 10`, `PROC_FASTOPEN_KEY`, `KEY_LENGTH = 16`; options select IPv4/IPv6 (`-4/-6`), procfs vs `TCP_FASTOPEN_KEY` sockopt (`-s`), and key rotation (`-r`, doubles `key_len` to allow primary+backup key material).
- Key operations: `get_keys()`/`set_keys()` read or write either procfs or sockopt format; `rotate_key()` first installs a new backup key on each listener, then swaps backup/primary on subsequent iterations.
- Traffic loop: `build_rcv_fd()` creates `N_LISTEN` TFO-enabled listeners with shared port and randomized keys; `connect_and_send()` sends one byte with `MSG_FASTOPEN`; `run_one_test()` epolls listeners/accepted sockets, optionally rotates one listener every `key_rotate_interval`, and repeats `10000` times.
- Dependencies: standalone kselftest-style C program using epoll and standard TCP APIs; wrapper script checks `TcpExtTCPFastOpenPassiveFail`.
- Risks/study notes: state is global (`do_sockopt`, `do_rotate`, `proc_fd`, `rcv_fds`); listener rotation is incremental across sockets, intentionally modeling partial rollout rather than atomic rotation.
