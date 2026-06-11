# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_ddc.c

Source group: `group-001435-59ef1317a274`
Grouped report: `Docs/researches/groups/group-001435-59ef1317a274_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_ddc.c`
- Purpose: generic DDC transport layer for I2C-over-DDC, AUX, SCDC, and a small amount of retimer/vendor-AUX access; file comment explicitly excludes higher-level detection/training policy.
- Important symbols: `ddc_service_construct()` builds `ddc_service` from BIOS GPIO/I2C data; `link_query_ddc_data()` is the main read/write entry point; `submit_aux_command()` chunks AUX payloads at `DEFAULT_AUX_MAX_DATA_SIZE`; `try_to_configure_aux_timeout()` programs engine timeout and applies a fixed-VS workaround.
- Configuration/constants: `EDID_SEGMENT_SIZE`, defer-delay constants, `DP_TRANSLATOR_DELAY`, and hard-coded branch identifiers (`DpVga`, `m2DVIa`, `3393N2`) drive device-specific AUX delay behavior.
- Dependencies: BIOS I2C info (`dc_bios->funcs->get_i2c_info`), GPIO DDC creation/destruction, `dm_helpers_submit_i2c()`, DCE AUX transfer helpers, and DPCD helpers such as `core_link_write_dpcd()`.
- Integration role: all higher DP capability probing, SCDC writes, and many DPCD/AUX flows depend on this layer to choose between native I2C and AUX transport and to preserve transaction semantics like `mot`.
- Risks/study notes: behavior is highly workaround-heavy and device-ID-driven; `memcmp(..., sizeof(branch_dev_name))` compares full fixed-size buffers; timeout and defer handling differ for legacy DDC vs DMUB AUX; SCDC reads intentionally discard some values, so this file mostly performs side effects rather than validation.
