# Research: sources/bpf-next/sound/soc/intel/avs/control.h

Source group: `group-004358-f4154d1bdc42`
Grouped report: `Docs/researches/groups/group-004358-f4154d1bdc42_research.md`

## `sources/bpf-next/sound/soc/intel/avs/control.h`
Purpose: small public header for the AVS mixer-control layer. Important content is `struct avs_control_data` with stable `id` plus cached per-channel values, and the prototypes for volume/mute ALSA callbacks. Integration role: used by topology/control construction code elsewhere to attach AVS-specific private data to SOC controls. Risks/study notes: cache length is fixed to `SND_SOC_TPLG_MAX_CHAN`, so callers must respect the same cap as the get/put implementations.
