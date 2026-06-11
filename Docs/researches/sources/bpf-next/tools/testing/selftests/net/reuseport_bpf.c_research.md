# Research: sources/bpf-next/tools/testing/selftests/net/reuseport_bpf.c

Source group: `group-004652-9897665beafc`
Grouped report: `Docs/researches/groups/group-004652-9897665beafc_research.md`

## `sources/bpf-next/tools/testing/selftests/net/reuseport_bpf.c`
- Purpose and role: broad SO_REUSEPORT BPF selector test suite for CBPF and eBPF across IPv4/IPv6, UDP/TCP, and IPv4-mapped-IPv6.
- Important symbols and dependencies: address constructors, BPF attach helpers (`attach_ebpf`, `attach_cbpf`), group construction (`build_recv_group`), sender path using `MSG_FASTOPEN`, verifier-related memlock constructor/destructor, and edge-case tests (`test_extra_filter`, `test_filter_no_reuseport`, `test_filter_without_bind`). `setup_netns()` isolates loopback-only testing.
- Risks and study notes: depends on BPF syscall support, TCP Fast Open sysctl mutability, and memlock limits. The core behavior check is `test_recv_order()`: port number modulo determines which reuseport member should receive a message.
