# Research: sources/bpf-next/include/linux/mlx5/fs_helpers.h

Source group: `group-003785-dbb7fdc68081`
Grouped report: `Docs/researches/groups/group-003785-dbb7fdc68081_research.md`

## `sources/bpf-next/include/linux/mlx5/fs_helpers.h`
- Purpose: small inline helpers for recognizing whether a flow-spec match describes an outer IPv4 or IPv6 flow.
- Important symbols/configuration: `_mlx5_fs_is_outer_ipv_flow()` is the shared implementation; `mlx5_fs_is_outer_ipv4_flow()` and `mlx5_fs_is_outer_ipv6_flow()` are typed wrappers. The helper handles two hardware encodings: direct `outer_ip_version` matching when supported, or exact ethertype matching otherwise.
- Dependencies: includes `mlx5_ifc.h` and relies on mlx5 capability/match accessor macros (`MLX5_CAP_FLOWTABLE_NIC_RX`, `MLX5_ADDR_OF`, `MLX5_GET`) plus Ethernet protocol constants.
- Integration role: convenience logic for steering code that needs to branch on IPv4/IPv6 based on match criteria buffers instead of parsed packets.
- Risks: behavior is capability-sensitive; callers may get different classification paths depending on `ft_field_support.outer_ip_version`. Invalid `version` values return `false`. Exact-match assumptions (`0xffff` for ethertype, `0xf` for IP version) are strict and tied to hardware match encoding.
- Study notes: the important detail is that the helper inspects both match criteria and match value buffers, not just the value. This is a good example of how mlx5 flow code treats “field is matched” and “field equals X” as separate conditions.
