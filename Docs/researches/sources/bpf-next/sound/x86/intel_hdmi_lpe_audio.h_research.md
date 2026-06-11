# Research: sources/bpf-next/sound/x86/intel_hdmi_lpe_audio.h

Source group: `group-004412-36d466d05757`
Grouped report: `Docs/researches/groups/group-004412-36d466d05757_research.md`

## `sources/bpf-next/sound/x86/intel_hdmi_lpe_audio.h`
- Purpose: register definitions, hardware constants, and bitfield unions for the Intel HDMI LPE audio block.
- Important symbols/configuration: buffer/period/rate limits (`HAD_*`), DP link rates and Maud constants, register offsets (`AUD_*`), unions for `aud_cfg`, channel status, CTS/N, buffer config/address/length, control state, infoframe words.
- Dependencies: consumed directly by `intel_hdmi_audio.c`.
- Integration role: forms the hardware ABI layer for MMIO programming.
- Risks: union bitfields encode hardware layout; portability assumes compiler/kernel conventions match expected layout. Constants like `HAD_MAX_BUFFER` and 64-byte alignment rules directly constrain ALSA runtime behavior.
- Study notes: this file is the best reference for deciphering register writes in `intel_hdmi_audio.c`.
