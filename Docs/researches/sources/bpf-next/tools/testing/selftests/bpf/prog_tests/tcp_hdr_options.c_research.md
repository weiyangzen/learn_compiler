# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tcp_hdr_options.c

Source group: `group-004587-11f473f662c2`
Grouped report: `Docs/researches/groups/group-004587-11f473f662c2_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tcp_hdr_options.c`
- Purpose: comprehensive validation of TCP header option read/write callbacks in sockops/cgroup programs, including normal establishment, non-experimental mode, syncookies, fast open, FIN handling, and miscellaneous callback classification.
- Important symbols/config: expected option structs `exp_*`, stage trackers `hdr_stg`, map FDs `lport_linum_map_fd`/`hdr_stg_map_fd`, `CG_NAME`, `create_netns()`, `sk_fds_connect()` with optional fast open, and `reset_test()` which reinitializes BSS/data expectations.
- Dependencies: `test_tcp_hdr_options.skel.h`, `test_misc_tcp_hdr_options.skel.h`, `test_tcp_hdr_options.h`, cgroup attach via `bpf_program__attach_cgroup`, socket/network helpers, sysctl writes for syncookies/fastopen.
- Integration role: this file is the user-space oracle for option contents and per-socket stage transitions. It correlates BPF map state, BSS captures, and actual TCP handshake/FIN flows.
- Risks: highly stateful; depends on precise kernel TCP behavior for fast open, syncookies, delayed ACKs, and callback ordering. Repeated `unshare(CLONE_NEWNET)` without per-test teardown can complicate debugging.
- Study notes: `check_hdr_and_close_fds()` is the core validator. The `misc()` case also tests packet classification counts (`nr_syn`, `nr_data`, `nr_pure_ack`, `nr_fin`) and rejection behavior around header writes.
