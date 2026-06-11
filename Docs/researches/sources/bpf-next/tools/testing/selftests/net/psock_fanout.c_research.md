# Research: sources/bpf-next/tools/testing/selftests/net/psock_fanout.c

Source group: `group-004652-9897665beafc`
Grouped report: `Docs/researches/groups/group-004652-9897665beafc_research.md`

## `sources/bpf-next/tools/testing/selftests/net/psock_fanout.c`
- Purpose and role: packet socket fanout regression test covering control-plane validation and data-path distribution for multiple `PACKET_FANOUT_*` modes.
- Important symbols and dependencies: `sock_fanout_open()`, `sock_fanout_set_cbpf()`, `sock_fanout_set_ebpf()`, RX ring helpers, control tests (`test_unbound_fanout`, `test_control_*`, `test_unique_fanout_group_ids`), and `test_datapath()` with expected queue counts. Depends on `psock_lib.h`, raw packet sockets, loopback, BPF syscall, and optional `cfg_max_num_members` behavior.
- Risks and study notes: counts are deliberately exact and can be brittle around hashing collisions, hence retry logic with alternate ports. Study `test_datapath()` first; it shows how control options change observed queue occupancy.
