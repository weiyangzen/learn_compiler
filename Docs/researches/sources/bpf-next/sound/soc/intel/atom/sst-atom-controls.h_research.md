# Research: sources/bpf-next/sound/soc/intel/atom/sst-atom-controls.h

Source group: `group-004357-02f13584ea08`
Grouped report: `Docs/researches/groups/group-004357-02f13584ea08_research.md`

## `sources/bpf-next/sound/soc/intel/atom/sst-atom-controls.h`
- Purpose: Header defining SST DSP control ABI and the macro layer used to declare DAPM widgets, controls, route endpoints, path IDs, module IDs, command IDs, and packed IPC payloads.
- Important symbols: `enum sst_path_index`, `enum sst_module_id`, `enum sst_cmd`, `struct sst_dsp_header`, `struct sst_cmd_set_swm`, `struct sst_cmd_set_gain_dual`, `struct sst_cmd_sba_hw_set_ssp`, `struct sst_param_sba_ssp_slot_map`, `struct sst_ids`, `struct sst_gain_mixer_control`, `struct sst_algo_control`, `struct sst_enum`.
- Configuration/macros: `SST_FILL_DESTINATION*` and `SST_FILL_DEFAULT_DESTINATION()` encode DSP destination fields; `SST_PATH_*`, `SST_SWM_MIXER`, `SST_GAIN_KCONTROLS`, `SST_ALGO_KCONTROL_*`, and `SST_SSP_SLOT_CTL` generate static ASoC control/widget descriptors with compound-literal private state.
- Dependencies: Includes ASoC/TLV headers and depends on external `struct sst_pcm_format` and machine-specific constants from included platform headers. The packed structs are ABI-sensitive and are consumed directly by `sst-atom-controls.c`.
- Integration role: Serves as both protocol description and declarative DSL for the platform driver. Most runtime objects in `sst-atom-controls.c` are instances of these structs created through the macros here.
- Risks: Many object instances live as addresses of compound literals in static initializers; safe in this context, but awkward to reason about. Several enums expose values not used by the visible code (`VOIP`, `BT`, probe paths), so visible routing is a subset of the ABI surface.
- Study notes: This header is the key to decoding control names and firmware message layout. The path/module constants explain why control names embed pipe names and why `pipe_id | instance_id` is used in gain sends.
