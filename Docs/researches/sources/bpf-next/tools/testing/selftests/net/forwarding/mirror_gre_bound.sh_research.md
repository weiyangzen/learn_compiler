# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_bound.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_bound.sh`
Purpose: tests mirroring to GRE devices bound to a dummy underlay device in a separate overlay VRF, exercising overlay/underlay routing separation; key symbols are `switch_create()` with `ul`, `vrf-ol`, and `tunnel_create ... dev ul`, plus the standard `full_test_span_gre_dir()` calls; it depends on the mirror helper libraries and `lib.sh` VRF/tunnel primitives; study note: it is explicitly checking that tunnel offload still works when route resolution happens in a different VRF than the mirrored traffic domain.
