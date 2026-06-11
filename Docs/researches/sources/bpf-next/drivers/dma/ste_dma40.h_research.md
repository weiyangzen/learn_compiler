# Research: sources/bpf-next/drivers/dma/ste_dma40.h

Source group: `group-001271-7937b63265cc`
Grouped report: `Docs/researches/groups/group-001271-7937b63265cc_research.md`

## `sources/bpf-next/drivers/dma/ste_dma40.h`
- Purpose: public configuration header for DMA40 clients and the driver’s low-level builder code.
- Important symbols: `STEDMA40_MAX_SEG_SIZE`, `STEDMA40_MAX_PHYS`, mode enums (`stedma40_mode`, `stedma40_mode_opt`), burst/element-size constants, `stedma40_half_channel_info`, and `stedma40_chan_cfg`.
- Dependencies: DMAengine enums such as `enum dma_transfer_direction` and `enum dma_slave_buswidth`.
- Integration role: acts as the configuration ABI between board/client code, the top-level driver, and the LLI generation helpers.
- Risks: several constants are alias-style encodings rather than literal sizes (`STEDMA40_PSIZE_LOG_*` reuse physical values); `dev_type == -1` is used for memcpy memory endpoints; callers must satisfy hardware constraints later enforced in `d40_validate_conf()`.
- Study notes: map `mode_opt` to `d40_get_prmo()`, and map `src_info`/`dst_info` fields to `d40_phy_cfg()` / `d40_log_cfg()` in the low-level file.
