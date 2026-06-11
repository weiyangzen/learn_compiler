# Research: sources/bpf-next/drivers/staging/greybus/audio_apbridgea.c

Source group: `group-003316-e070d19f23f8`
Grouped report: `Docs/researches/groups/group-003316-e070d19f23f8_research.md`

## `sources/bpf-next/drivers/staging/greybus/audio_apbridgea.c`
- Purpose: thin protocol wrapper layer for the special APBridgeA audio-control channel.
- Important symbols: `gb_audio_apbridgea_set_config()`, `*_register_cport()`, `*_set_tx_data_size()`, `*_prepare_*()`, `*_start_*()`, `*_stop_*()`, `*_shutdown_*()`.
- Dependencies/integration: all requests are sent with `gb_hd_output(..., GB_APB_REQUEST_AUDIO_CONTROL, true)` and are consumed by `audio_codec.c` during stream setup/start/stop.
- Risks: runtime-PM ownership is asymmetric by design: `register_cport()` does `gb_pm_runtime_get_sync()` and `unregister_cport()` does `put_autosuspend()`, so failed or abandoned flows can strand the bundle active. The functions are protocol-specific and hardcode `i2s_port` usage patterns from callers.
- Study notes: unlike standard Greybus audio protocol helpers, this path talks through the host-device control endpoint rather than `gb_operation_sync()`.
