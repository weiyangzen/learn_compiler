# Research: sources/bpf-next/tools/testing/selftests/net/ovpn/test.sh

Source group: `group-004651-6e2e05316312`
Grouped report: `Docs/researches/groups/group-004651-6e2e05316312_research.md`

## `sources/bpf-next/tools/testing/selftests/net/ovpn/test.sh`
Purpose: main end-to-end OVPN DCO selftest, covering topology setup, YNL notification capture, baseline and large-payload traffic, LAN-behind-client reachability, optional float mode, throughput, key rollover, peer/key queries, deletion under traffic, timeout behavior, and JSON notification validation. Key functions are the staged helpers (`ovpn_prepare_network`, `ovpn_run_basic_traffic`, `ovpn_run_float_mode`, `ovpn_run_key_rollover`, `ovpn_run_notifications`, etc.), all driven by `OVPN_*` env settings from `common.sh`; dependencies include `tcpdump`, `ping`, `iperf3`, `jq`, namespaces, `ovpn-cli`, and the kernel module. Risks/study notes: packet-header validation is done with tcpdump BPF filters built from expected DATA_V2 headers, so it is precise but fragile; some operations are marked non-fatal for protocol-specific behavior, and notification validation depends on listener startup timing and exact fixture contents.
