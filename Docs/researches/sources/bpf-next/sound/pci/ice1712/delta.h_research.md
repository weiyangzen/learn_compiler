# Research: sources/bpf-next/sound/pci/ice1712/delta.h

Source group: `group-004248-143090f56261`
Grouped report: `Docs/researches/groups/group-004248-143090f56261_research.md`

## `sources/bpf-next/sound/pci/ice1712/delta.h`
Purpose: Delta-family board identification and GPIO pin map definitions shared by `delta.c` and the core.

Important symbols/configuration:
- `DELTA_DEVICE_DESC`: user-facing model string list.
- `ICE1712_SUBDEVICE_*`: PCI/subsystem IDs for Delta, Audiophile, VX442, Mediastation, Edirol variants.
- GPIO bit definitions grouped by hardware family:
  - shared: `ICE1712_DELTA_DFS`, `ICE1712_DELTA_SPDIF_*`
  - Delta1010: word-clock select/status bits
  - Delta44/66: AK4524 serial data/clock/chip-select pins
  - Audiophile/Delta410: `ICE1712_DELTA_AP_*`
  - Delta1010LT: multiplexed chip-select/address mask definitions
  - Delta66E and VX442: revised SPI/codec select pins

Dependencies:
- Exposes `extern struct snd_ice1712_card_info snd_ice1712_delta_cards[];`, so it depends on the card-info ABI from `ice1712.h`.

Integration role:
- Acts as the board contract between the generic core and Delta-specific implementation.
- Encodes all per-board GPIO semantics that `delta.c` turns into actual transactions and ALSA controls.

Risks:
- The header embeds hardware truth tables in macros; any incorrect polarity or mask affects all callers.
- Comments indicate some uncertainty, e.g. `ICE1712_DELTA_1010LT_WORDCLOCK` source meaning ends with `???`.

Study notes:
- This header is mostly authoritative board wiring data, not logic.
- Revision-specific variants (`DELTA1010E`, `DELTA66E`) are important because `delta.c` branches heavily on them.
