# Research: sources/bpf-next/tools/testing/selftests/drivers/net/bonding/mode-1-recovery-updelay.sh

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/mode-1-recovery-updelay.sh`
Wrapper regression for bond mode 1 recovery with various `updelay` values. It just sets up the generic lag topology and repeatedly calls `test_bond_recovery mode 1 miimon 100 updelay ...`; integration role is parameter sweep, not standalone logic.
