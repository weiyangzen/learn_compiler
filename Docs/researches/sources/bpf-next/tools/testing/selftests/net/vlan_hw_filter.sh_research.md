# Research: sources/bpf-next/tools/testing/selftests/net/vlan_hw_filter.sh

Source group: `group-004657-68843fe0cda8`
Grouped report: `Docs/researches/groups/group-004657-68843fe0cda8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/vlan_hw_filter.sh`
- Purpose: crash/regression checks around VLAN ID 0 and `rx-vlan-filter` with a bond device inside a netns.
- Important symbols/config: tests `test_vlan_filter_check`, `test_vlan0_del_crash_01/02/03`, `test_vid0_memleak`; simple `fail` and per-test `setup`/`cleanup`.
- Dependencies/integration: `ip`, `ethtool`, bond/veth support.
- Risks/study notes: these are mostly “did not crash” validations with generic error text; they do not deeply inspect state after operations.
