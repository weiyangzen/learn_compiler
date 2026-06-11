# Research: sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond_ipsec_offload.sh

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond_ipsec_offload.sh`
Purpose: validate XFRM/IPsec offload over an active-backup bond using `netdevsim` debugfs state. Key flows are namespace/netdevsim setup (`setup_env`, `setup_bond`), SA/policy creation on `bond0`, active-slave discovery with `jq`, failover retest, and final verification that SAs are removed from both netdevsim ports. Dependencies include debugfs, `netdevsim`, `jq`, `ip xfrm`, and shared `net/lib.sh`; risk note: it is hardware-simulation-specific and inspects brittle debugfs strings like `SA count=2 tx=3`.
