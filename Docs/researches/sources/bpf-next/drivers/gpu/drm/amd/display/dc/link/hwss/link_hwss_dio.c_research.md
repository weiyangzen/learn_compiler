# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_dio.c

Source group: `group-001434-2ae637f323b3`
Grouped report: `Docs/researches/groups/group-001434-2ae637f323b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_dio.c`
- Purpose: baseline DIO `link_hwss` implementation for classic DIG/DIO links, covering stream encoder setup/reset, stream attributes, DP link PHY control, MST allocation programming, and audio packet setup.
- Important symbols: `setup_dio_stream_encoder`, `reset_dio_stream_encoder`, `setup_dio_stream_attribute`, DP helpers like `enable_dio_dp_link_output`, `set_dio_dp_link_test_pattern`, and the exported singleton `dio_link_hwss`.
- Dependencies: heavily uses function-pointer vtables on `stream_encoder`, `link_encoder`, and `link->dc->link_srv`; selection of encoder depends on `config.unify_link_enc_assignment` and `link_enc_cfg_get_link_enc`.
- Integration role: this is the default HWSS backend returned by `get_dio_link_hwss()` and guarded by `can_use_dio_link_hwss()`, so higher-level link code can drive many signal types through one interface.
- Risks: many calls assume nested pointers and vtable entries exist; some operations check optional callbacks, others do not. DP tracing side effects are embedded in sequencing and are easy to break if reordered.
- Study notes: pay attention to signal-dependent branches: DP traces, non-RGB BE/FE connection, MST allocation table updates, and DP-vs-HDMI/DVI/LVDS audio/attribute handling.
