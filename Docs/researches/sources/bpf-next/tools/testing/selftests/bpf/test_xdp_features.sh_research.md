# Research: sources/bpf-next/tools/testing/selftests/bpf/test_xdp_features.sh

Source group: `group-004604-fe46319b0964`
Grouped report: `Docs/researches/groups/group-004604-fe46319b0964_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_xdp_features.sh`
- Purpose: shell harness for the `xdp_features` binary, running it across several XDP actions inside a veth/netns topology.
- Important symbols/config:
  - Creates a unique namespace `ns1-XXXXXX`, a veth pair `v1`/`v0`, assigns IPv4/IPv6 addresses, enables GRO, disables TX checksum offload.
  - `test_xdp_features()` runs sequential cases for `XDP_PASS`, `XDP_DROP`, `XDP_ABORTED`, `XDP_TX`, `XDP_REDIRECT`, and `XDP_NDO_XMIT`.
  - Uses `wait_for_dut_server()` polling `ss -tlp | grep -q xdp_features`.
- Dependencies:
  - External commands: `ip`, `ethtool`, `ss`, `pidof`, `kill`.
  - Binary `./xdp_features`.
- Integration role: black-box orchestration around an XDP test binary, ensuring appropriate network topology and cleanup.
- Risks:
  - Minimal error reporting because setup output is redirected to `/dev/null`.
  - Process detection via `pidof xdp_features` can kill unrelated instances.
  - Relies on polling for readiness rather than a stronger handshake.
- Study notes: this script is orchestration-only; feature semantics live in `xdp_features`, which is not shown here.
