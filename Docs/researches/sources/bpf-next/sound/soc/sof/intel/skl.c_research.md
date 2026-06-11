# Research: sources/bpf-next/sound/soc/sof/intel/skl.c

Source group: `group-004390-f74ee12a8072`
Grouped report: `Docs/researches/groups/group-004390-f74ee12a8072_research.md`

## `sources/bpf-next/sound/soc/sof/intel/skl.c`
- Purpose: Skylake/Kabylake HDA DSP ops initialization and chip descriptor definition.
- Important symbols: `skl_dsp_ipc_get_window_offset()`, `skl_dsp_ipc_get_mailbox_offset()`, exported mutable `sof_skl_ops`, `sof_skl_ops_init()`, and exported `skl_chip_info`.
- Dependencies: builds on `sof_hda_common_ops`, HDA IPC4 helpers (`hda_dsp_ipc4_*`), DAI helper `hda_set_dai_drv_ops()`, and IPC4 private state (`struct sof_ipc4_fw_data`).
- Integration role: converts common HDA ops into a Skylake-specific IPC4-capable ops table, sets manifest offset/mtrace type for cAVS 1.5 firmware, and exposes `skl_chip_info` for PCI descriptor users.
- Risks: `sof_skl_ops` is a global mutable struct copied from common ops at init time; callers must initialize before use. The code always allocates `sdev->private` for IPC4 metadata here.
- Study notes: this file is a good example of the “clone common ops, then override a few hooks” pattern reused by newer Intel platform files.
