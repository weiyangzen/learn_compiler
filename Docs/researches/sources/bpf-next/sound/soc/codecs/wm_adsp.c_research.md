# Research: sources/bpf-next/sound/soc/codecs/wm_adsp.c

Source group: `group-004350-0256d4f36cc2`
Grouped report: `Docs/researches/groups/group-004350-0256d4f36cc2_research.md`

## `sources/bpf-next/sound/soc/codecs/wm_adsp.c`
- Purpose: Shared Cirrus/Wolfson ADSP support library for ASoC codecs, covering firmware selection/loading, control export, power/run sequencing, compressed capture buffer handling, and fault/IRQ helpers.
- Important symbols/configuration: `wm_adsp_fw[]` is the core firmware table mapping firmware indices to filenames, compressed-stream direction, capabilities, and voice-trigger behavior. `wm_adsp_fw_get/put()` expose runtime firmware selection. `wm_adsp_request_firmware_files()` implements the filename search/fallback algorithm. `wm_adsp_control_add()` turns firmware coefficient controls into ALSA controls, with `wmfw_convert_flags()` switching large controls to TLV callbacks. `wm_adsp1_*`, `wm_adsp2_*`, and `wm_halo_*` wrap `cs_dsp` init/power/run flows. `wm_adsp_buffer_*` and `wm_adsp_compr_*` implement host-buffer discovery and compressed capture reads.
- Dependencies: `cs_dsp`/`wmfw` firmware infrastructure, ASoC control/DAPM APIs, compressed-audio core, workqueues, KUnit static stubs for testability.
- Integration role: This is a reusable backend used by codec drivers with embedded DSPs. It supplies exported symbols for init, event hooks, control plumbing, firmware lookup, compressed-stream ops, and error IRQ handlers.
- Risks: Many operations rely on `cs_dsp.pwr_lock` and asynchronous work (`boot_work`, control-creation work); sequencing bugs would be hard to diagnose. Firmware search has multiple fallback branches and optional/mandatory combinations. Host-buffer parsing supports both coeff-based and legacy layouts; version mismatches or missing host buffer pointers fail late at runtime.
- Study notes: Key reading order is `wm_adsp_fw[]` -> `wm_adsp_request_firmware_files()` -> `wm_adsp_power_up/run` -> `wm_adsp_buffer_init()` -> compressed stream ops. The KUnit-visible wrappers exist specifically to isolate firmware lookup behavior.
