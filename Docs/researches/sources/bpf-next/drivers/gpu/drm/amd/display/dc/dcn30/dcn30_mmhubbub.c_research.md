# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_mmhubbub.c

Source group: `group-001394-ccec15a57d7b`
Grouped report: `Docs/researches/groups/group-001394-ccec15a57d7b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_mmhubbub.c`
DCN3 MMHubbub writeback-memory implementation programs warmup DMA, frame-buffer addresses/sizes, arbitration, and watermarks for MCIF writeback. Key functions are `mmhubbub3_warmup_mcif()`, `mmhubbub3_config_mcif_buf()`, `mmhubbub3_config_mcif_arb()`, and the constructor; they integrate with generic DCN2 helpers for enable/disable/IRQ/dump and use address-packing macros `MCIF_ADDR/MCIF_ADDR_HIGH`. Risks/study notes: address alignment/bit slicing is hardware-specific and ABI-relevant, warmup uses a blocking `REG_WAIT`, and buffer sizing assumes pitch is 256-byte aligned and frame size can be expressed as `(pitch >> 8) * height`.
