# Research: sources/bpf-next/sound/soc/sof/intel/hda-dsp.c

Source group: `group-004388-eca1bcffaa44`
Grouped report: `Docs/researches/groups/group-004388-eca1bcffaa44_research.md`

## `sources/bpf-next/sound/soc/sof/intel/hda-dsp.c`
- Purpose: core HDA DSP control and power-management implementation: core power/reset/run, DSP power states, suspend/resume, interrupt gating, ROM/FW state decoding, and SoundWire interrupt helpers.
- Important symbols: core control APIs (`hda_dsp_core_*`, `hda_dsp_enable_core`), power-state setters (`hda_dsp_set_power_state_ipc3/ipc4`), suspend/resume/runtime PM entry points, `hda_dsp_d0i3_work`, state dump helpers, and SoundWire helpers like `hda_sdw_int_enable()`.
- Dependencies: relies on `struct sof_intel_dsp_desc` hardware descriptors, HDA controller helpers, IPC PM ops, PCI state handling, stream lists, and SoundWire context embedded in `struct sof_intel_hda_dev`.
- Integration role: this is the central lifecycle engine for HDA platforms; shared ops tables point most PM, debug, and core-management callbacks here.
- Risks/study notes: D0I0/D0I3/D3 transitions are heavily constrained and differ slightly between IPC3 and IPC4; many paths branch on `dspless_mode_selected`; ROM/FW state decoding tables are ABI-like documentation for failure analysis and should be read alongside boot code.
