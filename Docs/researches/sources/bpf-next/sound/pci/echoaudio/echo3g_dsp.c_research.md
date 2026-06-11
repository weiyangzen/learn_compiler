# Research: sources/bpf-next/sound/pci/echoaudio/echo3g_dsp.c

Source group: `group-004243-c7f14ae2ca92`
Grouped report: `Docs/researches/groups/group-004243-c7f14ae2ca92_research.md`

## `sources/bpf-next/sound/pci/echoaudio/echo3g_dsp.c`
- Purpose: 3G-family board initialization and selected feature controls, especially external-box detection and phantom power.
- Important symbols/config: `init_hw()` loads firmware and interprets returned box type to set channel counts/capabilities; `set_mixer_defaults()` seeds digital/SPDIF state; `set_phantom_power()`.
- Dependencies/integration: relies on helpers implemented in `echoaudio_3g.c` (`load_asic`, `write_control_reg`, etc.) and shared Echoaudio core.
- Risks/study notes: `local_irq_enable()` in init is unusual and worth scrutiny; returned firmware result doubles as box-type discriminator, so error-vs-box-type handling is tightly coupled.
