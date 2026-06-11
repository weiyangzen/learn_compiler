# Research: sources/bpf-next/sound/pci/ice1712/hoontech.h

Source group: `group-004248-143090f56261`
Grouped report: `Docs/researches/groups/group-004248-143090f56261_research.md`

## `sources/bpf-next/sound/pci/ice1712/hoontech.h`
Purpose: Hoontech-family board IDs and GPIO/box-configuration macros used to construct serial control bytes for external boxes and modified Value hardware.

Important symbols/configuration:
- `HOONTECH_DEVICE_DESC` and `ICE1712_SUBDEVICE_*` identify supported models, including dummy IDs for model-forced variants.
- Macros like `ICE1712_STDSP24_0_BOX`, `ICE1712_STDSP24_3_MUTE`, `ICE1712_STDSP24_SET_ADDR`, `ICE1712_STDSP24_CLOCK` mutate the cached `boxbits[]` bytes.
- Box config flags: `ICE1712_STDSP24_DAREAR`, `ICE1712_STDSP24_MUTE`, `ICE1712_STDSP24_INSEL`, plus per-box channel/MIDI enable bits.
- Modified hardware constants for DSP24 Value: `ICE1712_STDSP24_AK4524_CS`, `*_SERIAL_DATA`, `*_SERIAL_CLOCK`.

Dependencies:
- Exports `snd_ice1712_hoontech_cards[]` for the generic probe path.

Integration role:
- This header is effectively a mini-protocol definition for the external Hoontech box latch mechanism.
- `hoontech.c` relies on these macros to keep register construction readable and consistent.

Risks:
- Macro-heavy mutation of byte arrays is compact but hard to audit.
- Dummy IDs mean model selection can override actual subsystem identification; useful, but easier to misconfigure.

Study notes:
- Understanding `boxbits[4]` plus these macros is the key to reading `hoontech.c`.
- The macros encode stateful packet assembly rather than direct hardware register writes.
