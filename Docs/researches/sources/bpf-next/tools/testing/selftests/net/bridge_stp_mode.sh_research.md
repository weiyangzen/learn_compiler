# Research: sources/bpf-next/tools/testing/selftests/net/bridge_stp_mode.sh

Source group: `group-004639-514618ee4fb8`
Grouped report: `Docs/researches/groups/group-004639-514618ee4fb8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/bridge_stp_mode.sh`
Bridge STP mode selftest for the `IFLA_BR_STP_MODE` netlink attribute. It verifies default `auto`, user/kernel/auto transitions, rejection of mode changes while STP is active, idempotent same-mode sets, userspace-vs-kernel STP selection in namespaces, atomic `stp_mode + stp_state` updates, and persistence across disable/enable cycles. Dependencies are `iproute2` bridge support with `stp_mode`, `jq`, and namespace helpers from `lib.sh`. Integration role is precise rtnetlink/bridge policy coverage.
