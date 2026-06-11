# Research: sources/bpf-next/tools/testing/selftests/net/io_uring_zerocopy_tx.c

Source group: `group-004646-afe0061f8e4d`
Grouped report: `Docs/researches/groups/group-004646-afe0061f8e4d_research.md`

## `sources/bpf-next/tools/testing/selftests/net/io_uring_zerocopy_tx.c`
- Purpose: userspace transmitter benchmark/selftest for `io_uring` send, send zerocopy, and fixed-buffer zerocopy on TCP/UDP over IPv4/IPv6.
- Important symbols/configuration:
  - Modes: `MODE_NONZC`, `MODE_ZC`, `MODE_ZC_FIXED`, `MODE_MIXED`.
  - Runtime knobs are globals parsed from CLI: `cfg_mode`, `cfg_nr_reqs`, `cfg_family`, `cfg_payload_len`, `cfg_port`, `cfg_runtime_ms`, `cfg_cork`.
  - `do_tx()` drives the test: queue init, optional buffer registration, request submission loop, CQE/notification accounting, throughput printout.
  - Uses `IORING_CQE_F_MORE` and `IORING_CQE_F_NOTIF` to validate zerocopy completion semantics.
- Dependencies/integration:
  - Depends on `io_uring/mini_liburing.h`.
  - Consumed by `io_uring_zerocopy_tx.sh`, which supplies peer namespaces and a receiver (`msg_zerocopy`).
  - Socket destination state comes from `cfg_dst_addr` populated by `parse_opts()`.
- Risks/notes:
  - `MSG_WAITALL` as send flags is unusual; here it mainly exercises kernel path rather than representing normal application use.
  - `MODE_MIXED` randomly chooses among 0..2, so it never emits mixed-mode notification tags distinct from `ZC_TAG`.
  - Completion logic is strict and exits on any unexpected CQE shape, which is useful for regression detection but not resilient to API evolution.
  - Study `compl_cqes` handling: normal send CQEs with `F_MORE` increment outstanding notifications; notification CQEs decrement without counting toward send completions.
