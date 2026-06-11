# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/post_meter.h

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/post_meter.h`
- `Purpose:` Post-meter API and metadata register mapping definition.
- `Key symbols:` `packet_color_to_reg`, `enum mlx5e_post_meter_type`, FT getter prototypes.
- `Dependencies / integration:` Consumed by police/post-action orchestration.
- `Risks / study notes:` In disabled builds only MTU FT getters are stubbed in this snippet; full caller-side ifdefs likely live elsewhere.
