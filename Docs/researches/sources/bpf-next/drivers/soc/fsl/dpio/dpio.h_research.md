# Research: sources/bpf-next/drivers/soc/fsl/dpio/dpio.h

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/fsl/dpio/dpio.h`
- Purpose: public internal header for the DPIO MC command wrapper API.
- Important symbols: `enum dpio_channel_mode`, `struct dpio_cfg`, `struct dpio_attr`, and function prototypes for open/close/enable/disable/query/reset/stashing.
- Dependencies/integration: used by the driver layer and likely other local MC-related code.
- Risks: ABI-facing field semantics are documented here but enforced in firmware.
- Study notes: `qbman_portal_ce_offset/ci_offset` are attributes, but the visible probe path maps regions directly from MC device resources instead.
