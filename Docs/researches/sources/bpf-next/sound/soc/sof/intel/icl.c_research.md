# Research: sources/bpf-next/sound/soc/sof/intel/icl.c

Source group: `group-004389-b341f3f49918`
Grouped report: `Docs/researches/groups/group-004389-b341f3f49918_research.md`

## `sources/bpf-next/sound/soc/sof/intel/icl.c`
- Purpose/Integration: Ice Lake platform specialization layered on the common HDA code, especially IPC3/IPC4 ops selection, debug map registration, ICCMAX firmware boot, and post-firmware HPRO core handling.
- Key symbols/deps/risks/study notes: `sof_icl_ops_init()` clones `sof_hda_common_ops` then selects `cnl_*` IPC handlers for IPC3 or IPC4, allocates `sof_ipc4_fw_data` when needed, and installs `icl_dsp_post_fw_run()`; `icl_dsp_post_fw_run()` powers/stalls core 3 when HPRO is enabled; `icl_chip_info` wires ICL-specific register layout and SoundWire callbacks. Risks: core-3 stall/power sequencing is generation-specific and easy to regress, and IPC flavor changes `sdev->private` shape and boot path.
