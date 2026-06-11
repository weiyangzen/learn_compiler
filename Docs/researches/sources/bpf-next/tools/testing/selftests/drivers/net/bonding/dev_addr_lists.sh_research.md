# Research: sources/bpf-next/tools/testing/selftests/drivers/net/bonding/dev_addr_lists.sh

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/dev_addr_lists.sh`
Purpose: validate bonding cleanup of unicast/multicast address lists and LACPDU multicast listener programming. It reuses `lag_lib.sh` for generic LAG cleanup tests in mode 1 and 802.3ad, and has `bond_listen_lacpdu_multicast()` to verify the `01:80:c2:00:00:02` entry appears/disappears on slaves as the bond goes up/down. Risk/study note: the test manually calls `cleanup` inside helper flow and also relies on a trap.
