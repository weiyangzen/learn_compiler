# Research: sources/bpf-next/tools/testing/selftests/net/test_vxlan_under_vrf.sh

Source group: `group-004656-35053edc130c`
Grouped report: `Docs/researches/groups/group-004656-35053edc130c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/test_vxlan_under_vrf.sh`
Purpose: end-to-end VXLAN connectivity test with the underlay moved into a non-default VRF.

Important symbols/config:
- Four namespaces: two “hypervisors” (`hv_1`, `hv_2`) and two “VMs” (`vm_1`, `vm_2`).
- `setup-hv-networking()` creates `vrf-underlay`, `br0`, and `vxlan0` bound to `veth0`.
- `setup-vm()` attaches per-VM veths to the hypervisor bridge.
- Static all-zero FDB entries on `vxlan0` provide remote VTEP reachability.

Dependencies:
- `lib.sh` for `setup_ns` / `cleanup_ns`.
- Standard `ip`, `bridge`, `ping`.

Integration role:
- Validates that VXLAN keeps working when the underlay interface is first in the default VRF, then enslaved to `vrf-underlay` and `vxlan0` is cycled down/up.

Risks:
- Minimal harnessing: no explicit skip/version checks, no per-test isolation, `set -e` makes it fail-fast.
- The test only checks basic ping reachability, not finer routing or VRF corner cases.

Study notes:
- The important behavior is the rebind sequence: `link set veth0 vrf ...`, then `vxlan0 down/up`.
