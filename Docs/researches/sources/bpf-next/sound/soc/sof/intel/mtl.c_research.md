# Research: sources/bpf-next/sound/soc/sof/intel/mtl.c

Source group: `group-004389-b341f3f49918`
Grouped report: `Docs/researches/groups/group-004389-b341f3f49918_research.md`

## `sources/bpf-next/sound/soc/sof/intel/mtl.c`
- Purpose/Integration: Meteor Lake ACE IPC4 implementation: host/DSP IPC handshake, interrupt enable/disable, DSP subsystem power-up/down, ROM boot sequencing, post-firmware SoundWire enablement, debug dump, and shared op-setup used by MTL-derived platforms.
- Key symbols/deps/risks/study notes: `mtl_ipc_send_msg()` supports delayed transmit when the channel is busy; `mtl_enable_interrupts()` and `mtl_enable_sdw_irq()` program ACE interrupt fabric; `mtl_dsp_pre_fw_run()/mtl_dsp_cl_init()` power the subsystem and drive ROM purge/boot; `sof_mtl_set_ops()` builds the IPC4 ops table and allocates `sof_ipc4_fw_data`; `mtl_chip_info`/`arl_s_chip_info` define generation descriptors. Risks: IPC handling depends on precise busy/done masking semantics, primary-core power ownership is host-only and special-cased, and boot error handling relies on register polls plus debug dumps after repeated failures.
