# Research: sources/bpf-next/tools/testing/selftests/net/psock_tpacket.c

Source group: `group-004652-9897665beafc`
Grouped report: `Docs/researches/groups/group-004652-9897665beafc_research.md`

## `sources/bpf-next/tools/testing/selftests/net/psock_tpacket.c`
- Purpose and role: regression/behavior test for `TPACKET_V1/V2/V3` RX/TX rings, including mmap layout walking, status transitions, and basic payload verification.
- Important symbols and dependencies: `struct ring`, `setup_ring`, `mmap_ring`, `bind_ring`, RX/TX walkers (`walk_v1_v2_rx`, `walk_tx`, `walk_v3_rx`), version-specific status helpers, and V3 block checks (`__v3_test_block_seq_num`, `__v3_test_block_len`). Uses `psock_lib.h` traffic helpers and `kselftest.h`.
- Risks and study notes: extremely ABI-sensitive to tpacket header layouts and status bits; V1 is skipped when user/kernel bit widths differ. The code is a strong reference for how userspace is expected to consume RX/TX rings correctly.
