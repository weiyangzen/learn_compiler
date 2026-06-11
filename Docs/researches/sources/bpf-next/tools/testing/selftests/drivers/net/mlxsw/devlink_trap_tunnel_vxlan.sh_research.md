# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_tunnel_vxlan.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_tunnel_vxlan.sh`
- Purpose: tests VXLAN `decap_error` exceptions and `overlay_smac_is_mc` drops over IPv4.
- Key symbols/config: payload builders encode full VXLAN frames: `ecn_payload_get()`, `reserved_bits_payload_get()`, `short_payload_get()`, `mc_smac_payload_get()`. `decap_error_test()` covers ECN mismatch, reserved bits, and truncated inner packet; `overlay_smac_is_mc_test()` checks multicast overlay source MAC handling.
- Dependencies/integration: bridge + VXLAN topology, `VXPORT` env, clsact on `$swp1`, and devlink trap drop/exception helpers.
- Risks/study notes: this file is effectively a protocol fuzzer for specific parser conditions. The short-packet case deliberately uses `skip_hw` because there may be no parsable inner frame.
