# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn314/dcn314_hwseq.c

Source group: `group-001428-29042cce4c85`
Grouped report: `Docs/researches/groups/group-001428-29042cce4c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn314/dcn314_hwseq.c`
- Purpose: implements DCN3.14-specific ODM/DSC handling, pixel-rate-divider calculation, FIFO/DCCG/DIO resync, link-disable workaround, DPP root-clock control, and DPP/DSC PG control.
- Important symbols: `update_dsc_on_stream()` configures per-pipe DSC blocks and OPTC DSC state across ODM chains; `get_odm_config()` walks `prev_odm_pipe`/`next_odm_pipe`; `dcn314_update_odm()` programs ODM combine/bypass, out-rate control, OPP pipe clocks, and DSC disconnect cleanup.
- Important symbols: `dcn314_calculate_dccg_k1_k2_values()` derives DCCG pixel rate dividers from signal type, YCbCr420, two-pixels-per-container, and ODM factor; `dcn314_calculate_pix_rate_divider()` stores those factors in the master pipe context.
- Important symbols: `dcn314_resync_fifo_dccg_dio()` temporarily disables eligible OTGs, resets sync context, triggers DCCG FIFO resync, then restores ODM config and re-enables CRTCs. `dcn314_disable_link_output()` wraps link disable with eDP backlight/DMCU PHY handling and applies `apply_symclk_on_tx_off_wa()` to preserve PHY-generated SYMCLK when OTG still references it.
- Dependencies/integration: depends on resource ODM helpers, DCCG root-clock interfaces, link HWSS lookup, stream encoder FIFO state, current vs pending `dc_state`, and DSC/OPTC/DPP block vtables.
- Risks: ODM/DSC sequencing is complex and multi-pipe. Incorrect slice width or RMU/DSC assumptions could break split-stream output. The SYMCLK workaround intentionally reprograms PHY clocks after disable-link to maintain OTG dependencies; that is fragile but clearly documented.
- Study notes: this is the richest minor-generation specialization in the subset and a strong reference for how AMD layers targeted hardware workarounds over the shared hwseq framework.
