# Research: sources/bpf-next/include/sound/ac97/regs.h

Source group: `group-003849-07ee5c21b9c5`
Grouped report: `Docs/researches/groups/group-003849-07ee5c21b9c5_research.md`

## `sources/bpf-next/include/sound/ac97/regs.h`
Pure register/bit-definition header for AC'97 codecs: standard register addresses, slot numbering, capability bits, powerdown, extended audio/modem, S/PDIF, paging, and GPIO/status encodings. It integrates as the shared numeric ABI for AC97 controller/codec code, with low-level risk concentrated in alias-heavy slot constants and dense bitfields where wrong masks or revision assumptions would silently misprogram hardware.
