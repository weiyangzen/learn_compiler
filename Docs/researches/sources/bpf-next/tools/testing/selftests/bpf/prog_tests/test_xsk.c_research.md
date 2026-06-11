# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_xsk.c

Source group: `group-004589-eaeae8768df5`
Grouped report: `Docs/researches/groups/group-004589-eaeae8768df5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_xsk.c`
- Purpose: main AF_XDP/XSK selftest harness. It builds packet streams, configures UMEM/XSK sockets, drives TX/RX traffic, swaps XDP programs, and implements many named scenarios such as invalid descriptors, multi-buffer, shared UMEM, metadata, adjust-tail, ring sizing, and busy-poll behavior.
- Important symbols: `xsk_configure_umem()`, `xsk_configure_socket()`, `thread_common_ops()`, `send_pkts()`, `receive_pkts()`, `worker_testapp_validate_{tx,rx}()`, `testapp_validate_traffic()`, and the large family of `testapp_*()` cases. Packet modeling is centered on `struct pkt_stream` and helpers like `pkt_stream_generate_custom()`, `pkt_nb_frags()`, `pkt_generate()`, `is_frag_valid()`, and `is_offset_correct()`.
- Dependencies: libbpf AF_XDP APIs (`xsk_umem__create`, `xsk_socket__create`, ring helpers), BPF skeleton `xsk_xdp_progs.skel.h`, local helpers from `network_helpers.h`, `xsk_xdp_common.h`, and `test_xsk.h`, plus pthreads, `poll()`, `mmap()`, and socket options like `SO_BUSY_POLL`.
- Integration role: orchestrates both interface-local setup and cross-interface validation. It attaches per-test XDP programs/maps, updates `xskmap`, manages fill/completion rings, and validates kernel-reported statistics through `XDP_STATISTICS`.
- Risks: heavy mutable global/test state (`pkts_in_flight`, `barr`, per-test reused `ifobject`/`pkt_stream` pointers) makes ordering and cleanup correctness critical. Multi-fragment and shared-UMEM paths intentionally exercise invalid inputs, so subtle off-by-one or stale-pointer bugs would be easy to mask.
- Study notes: start with `test_init()`/`__test_spec_init()`, then trace `testapp_validate_traffic()` into `__testapp_validate_traffic()`, thread workers, `thread_common_ops()`, and finally the send/receive loops. The bottom-half `testapp_*()` functions are scenario definitions, not independent frameworks.
