# Research: sources/bpf-next/tools/testing/selftests/net/ppp/pppoe.sh

Source group: `group-004652-9897665beafc`
Grouped report: `Docs/researches/groups/group-004652-9897665beafc_research.md`

## `sources/bpf-next/tools/testing/selftests/net/ppp/pppoe.sh`
- Purpose and role: PPPoE selftest using a veth pair between server/client namespaces, `pppoe-server`, `pppd`, and the shared PPP connectivity checks.
- Important symbols and dependencies: `VETH_SERVER`/`VETH_CLIENT`, `PPPOE_LOG`, `require_command pppoe-server`, `modprobe -q pppoe`, runtime discovery of `pppoe.so`, server startup with `pppoe-server ... -g "$PPPOE_PLUGIN"`, client startup with `pppd ... plugin "$PPPOE_PLUGIN" nic-"$VETH_CLIENT"`.
- Risks and study notes: plugin path resolution is distro-sensitive; the script explicitly notes older `pppoe-server` versions may ignore `-g`. Failure triage is aided by the `/dev/log` capture and log dump on test failure.
