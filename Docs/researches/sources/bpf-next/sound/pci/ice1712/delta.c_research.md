# Research: sources/bpf-next/sound/pci/ice1712/delta.c

Source group: `group-004248-143090f56261`
Grouped report: `Docs/researches/groups/group-004248-143090f56261_research.md`

## `sources/bpf-next/sound/pci/ice1712/delta.c`
Purpose: board-specific low-level support for M-Audio Delta-family and Digigram VX442 cards on top of the generic ICE1712 core. It wires up GPIO/SPI/I2C-like transactions, S/PDIF behavior, AKM codec handling, suspend/resume hooks, and ALSA controls, then exposes the card table `snd_ice1712_delta_cards`.

Important symbols/configuration:
- `ap_cs8427_*`: bit-banged CS8427 access over GPIO for cards that present the transceiver via SPI-style pins instead of native ICE1712 I2C.
- `snd_ice1712_delta_cs8403_spdif_write`, `delta_spdif_*`, `delta_setup_spdif`: board-specific S/PDIF status-bit encoding for CS8403/CS8404-like transmitters on older Delta variants.
- `delta_*_ak4524_lock`, `vx442_ak4524_lock`: choose GPIO chip-select addressing for AK4524/AK4528/AK4529 codecs per board layout.
- `delta_1010_set_rate_val`, `delta_ak4524_set_rate_val`, `vx442_ak4524_set_rate_val`: map sample-rate changes onto GPIO DFS bits or codec register writes.
- Static codec templates such as `akm_audiophile`, `akm_delta1010lt`, `akm_vx442` plus matching `snd_ak4xxx_private` data define bus wiring and chip capabilities.
- `snd_ice1712_delta_init` is the main board init path; `snd_ice1712_delta_add_controls` adds ALSA mixer/clock/S/PDIF controls.

Dependencies:
- Core ICE1712 services from `ice1712.h`: GPIO helpers, S/PDIF control framework, AKM helpers, CS8427 init, card registration hooks.
- ALSA codec helpers from `<sound/cs8427.h>` and `<sound/cs8403.h>`.
- Mutex/spinlock helpers protect GPIO and register access.

Integration role:
- Selected through `snd_ice1712_delta_cards[]` by subvendor ID or model override.
- Extends the generic driver with board-specific DAC/ADC counts, S/PDIF implementation choice, word-clock controls, and AKM codec setup.
- PM hooks restore external transceiver and codec state after resume.

Risks:
- GPIO bit-banging uses fixed `udelay()` timings and board-specific pin assumptions; fragile across undocumented revisions.
- Several paths reinterpret subvendor IDs based on EEPROM GPIO direction (`DELTA1010E`, `DELTA66E`), so EEPROM correctness matters.
- S/PDIF write paths intentionally skip hardware updates while a pro playback substream is active; control state and hardware state can temporarily diverge.
- `snd_BUG()` default branch in analog init means unexpected subvendors become hard failures.

Study notes:
- The file cleanly splits hardware families into CS8427-over-GPIO boards versus CS8403 status-bit boards.
- The AKM template/private-data pattern is the main abstraction for codec wiring reuse across many cards.
- Word-clock status on 1010LT is read indirectly from CS8427 register `0x10`, not from a GPIO bit.
