# Research: sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-vpuconfig.h

Source group: `group-002185-a4de3cbe201c`
Grouped report: `Docs/researches/groups/group-002185-a4de3cbe201c_research.md`

## `sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-vpuconfig.h`
- Product configuration constants for Wave5 silicon variants, work buffer sizes, default/min/max dimensions, command queue depths, and timeouts.
- Key symbols: product codes (`WAVE515_CODE`, `WAVE521C_CODE`, etc.), `PRODUCT_CODE_W_SERIES`, `W5_*ENC*` and `W5_*DEC*` picture constraints, `VPU_ENC_TIMEOUT`, `WAVE521_COMMAND_QUEUE_DEPTH`, common/temp buffer sizes.
- Dependencies: used broadly by platform, API, and front-end code.
- Integration role: central source of hardware limits and sizing formulas that shape format negotiation and auxiliary allocation.
- Visible risks: several comments use `//` style and product-specific assumptions; `WAVE521_COMMAND_QUEUE_DEPTH` directly feeds minimum source buffer count, so wrong values would surface as userspace queueing requirements.
- Study notes: for encoder behavior, the important constants are default size `416x240`, min `256x128`, raw step `32x16`, codec step `8x8`, and timeout `60000ms`.
