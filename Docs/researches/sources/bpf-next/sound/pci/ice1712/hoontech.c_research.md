# Research: sources/bpf-next/sound/pci/ice1712/hoontech.c

Source group: `group-004248-143090f56261`
Grouped report: `Docs/researches/groups/group-004248-143090f56261_research.md`

## `sources/bpf-next/sound/pci/ice1712/hoontech.c`
Purpose: board-specific support for Hoontech/STAudio/Event cards, centered on custom GPIO shift-style control of external boxes and a simpler AK4524 path for the “Value” hardware variant.

Important symbols/configuration:
- `struct hoontech_spec`: runtime state for per-box GPIO images and box configuration flags.
- `snd_ice1712_stdsp24_gpio_write`: core strobe routine that clocks out one GPIO byte with deliberate delays.
- `snd_ice1712_stdsp24_*`: helpers for rear DAC selection, mute, input select, channel enable, MIDI routing, and second MIDI output.
- `hoontech_init`: shared init for STDSP24 and STAudio ADCIII, sets 8 DAC/ADC channels and programs all box states.
- `snd_ice1712_value_init`: special 2-in/2-out AK4524 initialization for modified “DSP24 Value” hardware.
- `snd_ice1712_ez8_init`: trivial EEPROM-derived GPIO initialization for Event EZ8.
- `snd_ice1712_hoontech_cards[]`: card table with dummy IDs for some model-selected variants.

Dependencies:
- ICE1712 core GPIO register access and AKM helper initialization.
- `hoontech.h` provides heavy macro support for bitfield manipulation.

Integration role:
- Supplies `chip_init` callbacks for Hoontech-family entries in the core probe flow.
- For standard DSP24-style hardware, it mostly programs external breakout-box routing rather than constructing ALSA controls in this file.

Risks:
- Timing-sensitive GPIO programming uses fixed `udelay/mdelay`; hardware tolerance is assumed.
- Comments explicitly document historically problematic box/MIDI configuration semantics and crossed inputs.
- The standard Hoontech path exposes no user control-building here, so current behavior is mostly whatever init-time defaults choose.

Study notes:
- Unlike Delta/EWS, this file is more about boot-time external-box latching than ongoing S/PDIF/control management.
- The “Value” variant bypasses the complex box logic and instead looks like a straightforward AK4524-wired stereo board.
