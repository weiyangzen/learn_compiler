# Research: sources/bpf-next/tools/testing/selftests/net/vlan_bridge_binding.sh

Source group: `group-004657-68843fe0cda8`
Grouped report: `Docs/researches/groups/group-004657-68843fe0cda8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/vlan_bridge_binding.sh`
- Purpose: operstate selftest for VLAN upper devices on a bridge with `bridge_binding` on/off and toggled under different link-down states.
- Important symbols/config: `setup_prepare`, `add_vlans`, `set_vlans`, `do_test_binding`, `do_test_binding_on/off`, individual toggle tests.
- Dependencies/integration: `lib.sh` advanced helpers (`adf_*`, `busywait`, `defer_scope_*`), `jq` for operstate inspection.
- Risks/study notes: expected-state matrices are positional and terse; correctness depends on async operstate settling and helper semantics not visible here.
