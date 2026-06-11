# Research: sources/bpf-next/sound/pci/echoaudio/mona_dsp.c

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/echoaudio/mona_dsp.c`
- Mona-specific DSP/ASIC policy. It chooses DSP firmware by generation, loads both PCI and external ASICs, switches PCI ASICs when rate/clock domain changes, and handles digital mode and input clock transitions.
- Important symbols: `load_asic()`, `switch_asic()`, `set_sample_rate()`, `set_input_clock()`, `dsp_set_digital_mode()`, plus standard init/default/clock-detect helpers.
- Dependencies: shared GML helpers, generic DSP routines, Mona firmware IDs, and GML control bits.
- Integration role: the board-specific layer that adds Mona’s ASIC-per-speed behavior on top of shared GML control-register logic.
- Risks: `set_sample_rate()` and `set_input_clock()` temporarily drop `chip->lock` around ASIC loads, so callers must assume hardware state can change during those windows. ADAT mode rejects S/PDIF clocking and can force 48 kHz reconfiguration.
- Study notes: compare `switch_asic()` here with Layla24’s `switch_asic()`; both reload ASICs dynamically, but the trigger conditions differ.
