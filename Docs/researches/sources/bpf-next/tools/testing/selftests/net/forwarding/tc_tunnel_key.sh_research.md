# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/tc_tunnel_key.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/tc_tunnel_key.sh`
Purpose: tests the `tunnel_key set ... nofrag` action flag using an external VXLAN device.

Important symbols/configuration: `h1_create()` builds `h1-et` as `vxlan ... external`, attaches clsact, and constrains MTUs so oversized encapsulated packets would fragment unless `nofrag` is set. `tunnel_key_nofrag_test()` installs ingress rules on `$swp1` that distinguish `ip_flags nofrag`, `firstfrag`, and `nofirstfrag`, then toggles the action between `nofrag` set and unset with `tc actions change`.

Dependencies: `tc_common.sh`, `lib.sh`, tunnel helpers, tc tunnel_key support.

Integration role: focused regression for outer-IP fragmentation control on encapsulation actions.

Risks/study notes: the test explicitly capability-checks `tc action ... nofrag`; packet sizes `930` vs `931` are chosen to straddle the effective encapsulation MTU boundary.
