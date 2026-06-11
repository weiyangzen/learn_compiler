# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxfw/mlxfw_mfa2_tlv_multi.h

Source group: `group-002576-e0bcd14e3b7a`
Grouped report: `Docs/researches/groups/group-002576-e0bcd14e3b7a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxfw/mlxfw_mfa2_tlv_multi.h`
Purpose: declarations and iteration macros for TLV/multi-TLV walking. Important symbols: `mlxfw_mfa2_tlv_foreach` and `mlxfw_mfa2_tlv_multi_foreach`. Integration role: gives the rest of the parser its structured traversal idiom; study note: iteration count for multi TLVs is `num_extensions + 1`, reflecting “first child plus extensions”.
