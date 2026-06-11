# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dsc/dcn401/dcn401_dsc.c

Source group: `group-001420-d27adef62e20`
Grouped report: `Docs/researches/groups/group-001420-d27adef62e20_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dsc/dcn401/dcn401_dsc.c`
Purpose: DCN4.01 DSC backend with its own register layout and slightly richer state readout, but still reusing generic config preparation. Key symbols: `dsc401_construct`, `dsc401_get_single_enc_caps`, `dsc401_read_state`, `dsc401_set_config`, `dsc401_enable/disable/disconnect`, and a local `dsc_write_to_registers`. Dependencies/integration: shares `dsc_prepare_config`/`dsc_config_log`/`dsc2_get_packed_pps` with older generations while adapting to new interrupt and forward-enable status registers. Risks/study notes: `dsc401_read_state` reads `SIMPLE_422` from `DSCC_PPS_CONFIG0`, while programming writes that bit in `DSCC_PPS_CONFIG1`; that discrepancy is worth verifying; DSCCIF programming is reduced versus DCN2.0 (`DSCCIF_CONFIG1` commented out), so register model changed materially.
