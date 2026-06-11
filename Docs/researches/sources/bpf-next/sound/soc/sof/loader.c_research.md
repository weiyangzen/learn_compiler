# Research: sources/bpf-next/sound/soc/sof/loader.c

Source group: `group-004392-81467673ade5`
Grouped report: `Docs/researches/groups/group-004392-81467673ade5_research.md`

## `sources/bpf-next/sound/soc/sof/loader.c`
- Purpose: generic SOF firmware loader for requesting firmware files, validating/ext-manifest parsing, resetting the DSP, loading modules, booting firmware, and unloading base firmware.
- Important symbols/configuration: `snd_sof_load_firmware_raw()` builds `fw_filename_prefix/fw_filename` and calls `request_firmware()`; `parse_ext_manifest()` comes from IPC-specific loader ops; `snd_sof_load_firmware_memcpy()` validates and resets before loading to DSP; `snd_sof_run_firmware()` waits on `boot_wait` until `fw_state` advances.
- Dependencies/integration: entirely driven by platform/IPC loader ops under `sdev->ipc->ops->fw_loader` plus platform reset/run hooks from `ops.h`.
- Risks: boot success depends on firmware sending the expected ready notification before `boot_timeout`; error cleanup only releases `basefw.fw`; ext-manifest handling can leave `ret` negative after firmware request succeeded.
- Study notes: this is the generic boot skeleton; platform- and IPC-specific code plugs in through loader ops and FW-ready notification paths.
