## `sources/bpf-next/sound/soc/codecs/wm8996.h`

This header is the WM8996 codec register definition surface for the ALSA SoC driver. It exposes a small public control API (`wm8996_detect()` plus `wm8996_polarity_fn`) and then a very large register/bitfield namespace that maps the hardware datasheet into C macros. The file is effectively the codec’s software-visible ABI to the device register map.

Important symbols and configuration:
- Clock/FLL selectors at the top (`WM8996_SYSCLK_MCLK1`, `...MCLK2`, `...FLL`, `WM8996_FLL_*`) define legal clock source IDs used by driver code.
- `wm8996_detect(struct snd_soc_component *, struct snd_soc_jack *, wm8996_polarity_fn)` is the only function declaration here; it suggests jack/accessory detection integration with an optional polarity callback.
- Register address macros cover all major hardware blocks: power management, mic bias/LDO, accessory and headphone detect, DC servo, clocking/FLL, AIF1/AIF2 serial audio ports, DSP1/DSP2 filters/DRC/EQ, DAC/DSP mixers, GPIO/pulls/interrupts, PDM speaker outputs, and a 512-entry write sequencer (`WM8996_WRITE_SEQUENCER_0`..`_511`).
- `WM8996_REGISTER_COUNT` is `706` while `WM8996_MAX_REGISTER` is `0x31FF`, so the map is sparse and consumers must not assume a dense register array.
- Field macros follow the common kernel codec pattern: raw bit value, `_MASK`, `_SHIFT`, `_WIDTH`, which supports `regmap_update_bits()`-style programming.

Dependencies and integration role:
- The declarations depend on ALSA SoC types `struct snd_soc_component` and `struct snd_soc_jack`; the header intentionally uses incomplete types and does not include ALSA headers itself.
- In practice this file is consumed by the codec implementation `.c` file and possibly machine-driver code needing WM8996-specific detect/clock constants.
- The macro layout is suited to Linux regmap/ASoC infrastructure, where register writes are symbolic and must match the silicon datasheet exactly.

Risks and maintenance concerns:
- The file is extremely large and repetitive, so manual edits are error-prone; it looks data-sheet-derived or auto-generated.
- Macro namespace reuse is deliberate but easy to misread: names like `WM8996_DAC1_VU` and `WM8996_IN1_VU` appear in multiple register sections with the same numeric value, which is legal but weakens locality when reading call sites.
- Because this is hardware contract code, any wrong address/mask/shift would silently misprogram clocks, power rails, jack detection, or DSP routing.
- Sparse register numbering plus the large write-sequencer window make off-by-one/register-range assumptions especially dangerous.

Study notes:
- Read it by subsystem, not linearly: power-up path, clock tree/FLL, AIF port formatting, DSP paths, output routing, interrupt/jack detect.
- The most integration-critical blocks are clock/FLL (`0x200`-`0x227`), AIF1/AIF2 (`0x300`-`0x32F`), mixer routing (`0x600`-`0x60A`), and jack/interrupt registers (`0x30`-`0x39`, `0x730`-`0x740`).
- Treat the write sequencer region (`0x3000` onward) as a separate feature: it is not ordinary audio-path state but programmable hardware sequencing support.
- Since the header contains only declarations and constants, behavior questions must be answered by the corresponding codec implementation, not inferred from this file alone.
