# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/aso.h

Source group: `group-002568-4afa557527a2`
Grouped report: `Docs/researches/groups/group-002568-4afa557527a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/aso.h`
- Purpose: public ASO constants, wire-format segments, and helper prototypes.
- Key symbols: WQE sizing macros (`MLX5_ASO_WQEBBS`, `_DATA`), `struct mlx5_wqe_aso_ctrl_seg`, `struct mlx5_wqe_aso_data_seg`, `struct mlx5_aso_wqe[_data]`, condition/data-mask enums, and opcode-mod values for IPsec/flow meter/MACsec.
- Dependencies/integration/risks: this header is ABI-adjacent because it defines exact WQE layout consumed by hardware; note `ASO_CTRL_READ_EN` is defined twice, which is harmless but noisy.
