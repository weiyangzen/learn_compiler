# Research: sources/bpf-next/sound/soc/intel/avs/control.c

Source group: `group-004358-f4154d1bdc42`
Grouped report: `Docs/researches/groups/group-004358-f4154d1bdc42_research.md`

## `sources/bpf-next/sound/soc/intel/avs/control.c`
Purpose: implementation of mixer control get/put/info hooks for AVS volume and mute controls backed by DSP modules. Important symbols are `avs_get_volume_module()` scanning `adev->path_list` for `PEAKVOL`/`GAIN` modules with matching `ctl_id`, and the four get/put helpers that sync cached values with DSP IPC when the module is active. Dependencies include topology-created `soc_mixer_control` objects, `avs_control_data`, IPC helpers like `avs_ipc_peakvol_get_volume()`, and path/pipeline/module lists guarded by `path_mutex` and `path_list_lock`. Integration role: this is the control-plane bridge from ALSA mixer elements to live DSP module instances. Risks/study notes: mute semantics invert DSP `mute` into ALSA boolean values; cached values persist even when no active module exists, so UI state can outlive path teardown.
