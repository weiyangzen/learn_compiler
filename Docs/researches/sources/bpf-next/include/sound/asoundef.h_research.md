# Research: sources/bpf-next/include/sound/asoundef.h

Source group: `group-003849-07ee5c21b9c5`
Grouped report: `Docs/researches/groups/group-003849-07ee5c21b9c5_research.md`

## `sources/bpf-next/include/sound/asoundef.h`
Constant library for digital audio/MIDI protocol definitions: IEC958/AES channel-status/subframe bits, CEA-861 audio infoframe fields, and standard MIDI command/controller numbers. It integrates as a cross-driver ABI vocabulary for S/PDIF/HDMI/MIDI handling, and the main risk is semantic misuse because many macros encode overlapping standard variants and consumer/professional interpretations in raw bitfields.
