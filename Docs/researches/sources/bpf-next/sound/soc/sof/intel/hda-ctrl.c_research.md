# Research: sources/bpf-next/sound/soc/sof/intel/hda-ctrl.c

Source group: `group-004388-eca1bcffaa44`
Grouped report: `Docs/researches/groups/group-004388-eca1bcffaa44_research.md`

## `sources/bpf-next/sound/soc/sof/intel/hda-ctrl.c`
- Purpose: low-level HDA controller capability discovery, reset/init/stop flow, and clock/power-gating control.
- Important symbols: `hda_dsp_ctrl_link_reset()`, `hda_dsp_ctrl_get_caps()`, `hda_dsp_ctrl_ppcap_enable()`, `hda_dsp_ctrl_clock_power_gating()`, `hda_dsp_ctrl_init_chip()`, and `hda_dsp_ctrl_stop_chip()`.
- Dependencies: uses the initialized `hdac_bus`, HDA register definitions, HDA codec helper entry points, MLINK helpers, and SOF PCI/DSP register accessors.
- Integration role: this file brings the host-side HDA controller to a usable state before codec probing, stream programming, or DSP IPC can work, and tears it back down on suspend/shutdown.
- Risks/study notes: capability walking depends on hardware-reported linked-list offsets and a bounded `SOF_HDA_MAX_CAPS` loop; init/stop sequence mixes codec wake, reset, interrupt, command-ring, and position-buffer programming, so ordering is critical.
