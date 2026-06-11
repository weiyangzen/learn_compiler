# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/pci_reset.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/pci_reset.sh`
- Purpose: verifies PCI reset support and that a reset actually recreates the port netdevice.
- Key symbols/config: checks that `DEVLINK_DEV` is PCI-backed, `reset_method` exists and equals `bus`, captures `ifindex` before/after writing `1` to `/sys/bus/pci/devices/$bdf/reset`.
- Dependencies/integration: uses `devlink_lib.sh`, `ip -j`, `jq`, and `udevadm settle`.
- Risks/study notes: hardware reset is inherently disruptive. The validation signal is netdevice recreation (`ifindex` change), not deeper datapath testing.
