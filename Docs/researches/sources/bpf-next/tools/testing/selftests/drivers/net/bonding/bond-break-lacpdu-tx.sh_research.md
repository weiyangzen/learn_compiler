# Research: sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond-break-lacpdu-tx.sh

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond-break-lacpdu-tx.sh`
Regression test for LACPDU transmission after changing a bond MAC address. It builds bridge+bond+veth topology, re-applies a bond sysfs parameter, then counts `0x8809` traffic with tc flower and `slowwait_for_counter`; dependencies are `../../../net/forwarding/lib.sh` and tc tooling.
