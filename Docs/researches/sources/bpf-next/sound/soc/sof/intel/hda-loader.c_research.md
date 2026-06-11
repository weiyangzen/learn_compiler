# Research: sources/bpf-next/sound/soc/sof/intel/hda-loader.c

Source group: `group-004388-eca1bcffaa44`
Grouped report: `Docs/researches/groups/group-004388-eca1bcffaa44_research.md`

## `sources/bpf-next/sound/soc/sof/intel/hda-loader.c`
- Purpose: generic HDA firmware/library loader and IMR-boot orchestrator for later Intel HDA platforms, plus parser for Intel cAVS extended-manifest config data.
- Important symbols: `cl_dsp_init()` for ROM bootstrap; code-loader stream helpers `hda_cl_prepare()`, `hda_cl_trigger()`, `hda_cl_cleanup()`, `hda_cl_copy_fw()`; main boot entry `hda_dsp_cl_boot_firmware()`; ICCMAX variant; IPC4 library loader `hda_dsp_ipc4_load_library()`; manifest parser `hda_dsp_ext_man_get_cavs_config_data()`.
- Dependencies: uses HDA ext streams, firmware payload offsets from `sdev->basefw`, chip descriptor callbacks like `cl_init`, and the extended-manifest types from `ext_manifest.h`.
- Integration role: this is the normal firmware boot path for shared HDA-common platforms and the runtime library loader for IPC4 firmware.
- Risks/study notes: boot path supports IMR restore, persistent DMA buffers, retry loops, and SoundWire wake processing; persistent CL buffer reuse can skip re-copying base firmware but must be invalidated after library loads; extended-manifest parsing only consumes a small token subset and validates element count from the header size.
