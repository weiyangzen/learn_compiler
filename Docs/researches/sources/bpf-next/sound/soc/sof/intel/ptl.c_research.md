# Research: sources/bpf-next/sound/soc/sof/intel/ptl.c

Source group: `group-004390-f74ee12a8072`
Grouped report: `Docs/researches/groups/group-004390-f74ee12a8072_research.md`

## `sources/bpf-next/sound/soc/sof/intel/ptl.c`
- Purpose: Panther Lake/WCL chip descriptors plus Panther Lake-specific microphone privacy handling layered on top of Lunar Lake ops setup.
- Important symbols: `sof_ptl_check_mic_privacy_irq()`, `sof_ptl_process_mic_privacy()`, `sof_ptl_set_mic_privacy()`, and workqueue callback `sof_ptl_mic_privacy_work()`; `sof_ptl_set_ops()` calls `sof_lnl_set_ops()` then injects `intel_configure_mic_privacy` into `struct sof_ipc4_fw_data`.
- Dependencies: HDA/SoundWire helpers from `hda.h`, `hda-ipc.h`, and mlink APIs (`hdac_bus_eml_*`); IPC4 private data from `ipc4-priv.h`; shared ACE register constants from `mtl.h` and `lnl.h`.
- Integration role: extends the common ACE/HDA stack with PTL-only mic privacy capability negotiation and interrupt handling, while `ptl_chip_info`/`wcl_chip_info` feed platform data into higher-level PCI descriptors elsewhere.
- Risks: mic privacy state is only read via SoundWire shim and only when `alt` plus `AZX_REG_ML_LEPTR_ID_SDW` match; wrong event routing would silently disable the feature. `INIT_WORK` occurs only when capability bits indicate enabled and not forced.
- Study notes: `ptl_chip_info` differs from `wcl_chip_info` mainly by core count and mic privacy hooks; that contrast shows which behaviors are PTL-only versus generic ACE 3.0.
