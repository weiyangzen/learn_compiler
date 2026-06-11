# Research: sources/bpf-next/tools/testing/selftests/net/test_vxlan_vnifiltering.sh

Source group: `group-004656-35053edc130c`
Grouped report: `Docs/researches/groups/group-004656-35053edc130c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/test_vxlan_vnifiltering.sh`
Purpose: exercises VXLAN VNI-filtering UAPI and datapath, including metadata VXLAN, per-VNI remote/group configuration, and mixed traditional/metadata deployments.

Important symbols/config:
- `TESTS` includes both API-only and several datapath variants.
- `setup-vm()` is the key constructor. It parses a compact `VATTRS` DSL:
  - `<vid>-<family>-<localip>-<group/remote>-<vtype>-<dstport>`
  - `vtype` selects traditional, `metadata`, `vnifilter`, or `vnifilterg`.
- For metadata/vnifilter devices it enables `external`, `vnifilter`, `vlan_tunnel on`, `bridge vlan ... tunnel_info`, and `bridge vni add ...`.

Dependencies:
- `lib.sh` for namespace cleanup/setup and waiting helpers.
- Tools: `ip`, `bridge`, `ping`.

Integration role:
- `vxlan_vnifilter_api()` checks creation/update constraints and immutability of the `vnifilter` flag.
- Datapath tests build tenant-separated bridges/VMs and verify connectivity with default remotes, per-VNI remotes, multicast groups, and mixed traditional/non-filtering VXLAN devices.

Risks:
- Visible bug: several calls use `check_hv_connectivity hv2addr1 hv2addr2` instead of `$hv2addr1 $hv2addr2`.
- `usage` is referenced in option parsing but not defined in the visible file.
- `setup-hv-networking()` call signatures are inconsistent; some callers pass extra unused arguments.
- `setup-vm()` parsing is brittle because it splits fields with `awk -F'-'`.

Study notes:
- This file is mainly a reference for how bridge VLAN tunnel mapping and `bridge vni` interact with collect-metadata VXLAN devices.
