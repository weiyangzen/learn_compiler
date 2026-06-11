# Research: sources/bpf-next/sound/soc/intel/avs/loader.c

Source group: `group-004358-f4154d1bdc42`
Grouped report: `Docs/researches/groups/group-004358-f4154d1bdc42_research.md`

## `sources/bpf-next/sound/soc/intel/avs/loader.c`
Purpose: firmware/module loading pipeline, including manifest parsing/verification, CLDMA vs HDA transport, IMR boot shortcut, and post-boot library management. Important symbols are the manifest structs/magic constants, `avs_fw_manifest_strip_verify()`, transport-specific loaders (`avs_cldma_load_*`, `avs_hda_load_*`, `avs_imr_load_basefw()`), and top-level boot helpers `avs_dsp_boot_firmware()` / `avs_dsp_first_boot_firmware()`. Dependencies include firmware request/release helpers, CLDMA, HDA stream DMA, IPC load commands, module metadata, and platform attributes (`CLDMA`, `IMR`, `ALTHDA`). Integration role: it owns the DSP code-loading ABI and populates runtime resource tables like `lib_names`, `fw_cfg`, and `hw_cfg`. Risks/study notes: version checks are strict unless `ignore_fw_version=1`; library caching is name-based and slot-oriented, so duplicated library names or stale slot state can cause confusing load behavior.
