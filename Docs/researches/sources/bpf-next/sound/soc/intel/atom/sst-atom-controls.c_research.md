# Research: sources/bpf-next/sound/soc/intel/atom/sst-atom-controls.c

Source group: `group-004357-02f13584ea08`
Grouped report: `Docs/researches/groups/group-004357-02f13584ea08_research.md`

## `sources/bpf-next/sound/soc/intel/atom/sst-atom-controls.c`
- Purpose: ASoC control layer for Intel Atom SST DPCM. It translates ALSA kcontrol/DAPM events into SST firmware IPC messages for slot routing, gains, algorithm parameters, SWM mixer topology, media paths, media loops, and SSP configuration.
- Important symbols: `sst_fill_byte_control()` and `sst_fill_and_send_cmd[_unlocked]()` are the generic IPC builders; `sst_send_slot_map()`, `sst_send_algo_cmd()`, `sst_send_gain_cmd()`, `sst_swm_mixer_event()`, `send_ssp_cmd()`, and `sst_dsp_init_v2_dpcm()` are the main outward-facing operations. Static maps `sst_ssp_tx_map`/`sst_ssp_rx_map` cache slot routing in driver memory until widgets are powered.
- Dependencies: Uses `struct sst_data`, global `sst->ops`, DSP message structs/macros from `sst-atom-controls.h` and `sst-mfld-dsp.h`, and ASoC/DAPM/kcontrol APIs. It assumes firmware command IDs, path IDs, and module IDs match the header definitions exactly.
- Integration role: This file is the glue between machine/DAI graph events and DSP runtime configuration. `sst_dsp_init_v2_dpcm()` registers widgets, routes, gain/algo/slot controls, initializes cached gain defaults, and maps controls back onto per-widget `sst_ids` lists for later replay on power-up.
- Risks: Heavy reliance on string matching in `sst_fill_widget_module_info()` makes control-to-widget binding fragile; several helpers require `drv->lock` by convention only; `sst_handle_vb_timer()` uses a function-static `timer_usage`, so usage is shared across all instances; slot-control arrays are 8 entries but enum max is effectively 5 (`none` + 4), leaving unsupported FW slots visible in names/macros.
- Study notes: The core design pattern is “cache in driver, send on DAPM power-on.” Read this file together with the macro-heavy header to understand how names encode pipe/module identity and how lists `algo_list`/`gain_list` drive replay.
