# Research: sources/bpf-next/tools/testing/selftests/net/psock_snd.c

Source group: `group-004652-9897665beafc`
Grouped report: `Docs/researches/groups/group-004652-9897665beafc_research.md`

## `sources/bpf-next/tools/testing/selftests/net/psock_snd.c`
- Purpose and role: packet-socket transmit regression test exercising raw vs datagram packet sockets, virtio headers, checksum offload metadata, GSO, VLAN insertion, truncation, and qdisc bypass.
- Important symbols and dependencies: config flags (`cfg_use_*`), packet builders (`build_vnet_header`, `build_eth_header`, `build_ipv4_header`, `build_udp_header`, `build_packet`), sender/receiver/sniffer pipeline (`do_tx`, `setup_rx`, `setup_sniffer`, `run_test`), option parsing constraints in `parse_opts()`. Depends on PF_PACKET/PF_INET sockets and loopback sysctl/address setup in `main()`.
- Risks and study notes: many cases test kernel validation paths rather than successful delivery; truncation and bad checksum-offset modes are expected failures. The data plane is intentionally synthetic and only IPv4/UDP over loopback is covered.
