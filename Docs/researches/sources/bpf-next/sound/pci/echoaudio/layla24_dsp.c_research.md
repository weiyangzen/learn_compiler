# Research: sources/bpf-next/sound/pci/echoaudio/layla24_dsp.c

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/echoaudio/layla24_dsp.c`
- Layla24-specific DSP/ASIC logic. It loads both PCI-card and external-box ASICs, supports standard and continuous sample rates, handles word/SPDIF/ADAT input clocks, and switches external ASICs when digital mode changes.
- Important symbols: `load_asic()`, `set_sample_rate()`, `set_input_clock()`, `switch_asic()`, `dsp_set_digital_mode()`, alongside the usual `init_hw()` and clock-detect helpers.
- Dependencies: shared GML helpers, `load_asic_generic()`, `LAYLA24_MAGIC_NUMBER`, `LAYLA24_CONTINUOUS_CLOCK`, GML control bits, and kernel allocation helpers (`kmemdup`, `kfree`) during ASIC switching.
- Integration role: encapsulates the unusual Layla24 external-box behavior that generic GML code cannot know.
- Risks: `switch_asic()` temporarily mutes and copies the monitor map across ASIC reloads; failure handling restores monitors, but any overlooked DSP state outside that buffer may still be lost. Continuous-rate mode writes frequency-reg semantics into `comm_page->sample_rate` and later overwrites it with the nominal rate, which is subtle.
- Study notes: this is the richest example of Echo runtime reconfiguration. Follow `dsp_set_digital_mode()` and `switch_asic()` carefully.
