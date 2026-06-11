# Research: sources/bpf-next/sound/soc/codecs/adav80x.c

Source group: `group-004270-61681f53b309`
Grouped report: `Docs/researches/groups/group-004270-61681f53b309_research.md`

## `sources/bpf-next/sound/soc/codecs/adav80x.c`
Purpose: shared ADAV801/803 codec implementation with dual DAIs (HiFi and Aux), analog routing, clock-tree control, PLL/sysclk output management, deemphasis, and playback/capture format handling.

Important symbols/configuration: large register/bit definition set for playback/capture paths, PLLs, internal clocks, DAC/ADC control, and interface modes; `struct adav80x` stores regmap, clock source, PLL source, per-DAI format, current rate, deemphasis state, and SYSCLK output power-down flags; DAPM graph includes DAC/ADC, PGAs, four AIF endpoints, three muxes, and dynamic clock routes using widget-check callbacks (`adav80x_dapm_sysclk_check`, `adav80x_dapm_pll_check`); controls include digital/analog volumes, switches, HPF, and software-managed deemphasis; DAI ops configure format, sample-rate-dependent ADC/DAC clocking, PCM word length, per-interface startup rate locking, and shutdown reset; component callbacks manage system clock source selection, SYSCLK output enables, PLL programming, bias, probe-time defaults, and resume sync.

Dependencies/integration: bus wrappers only provide regmap/device. No external platform data is visible here. DAI IDs index `adav80x_port_ctrl_regs` to program primary vs aux interface registers.

Risks: `ADAV80X_DAC_CTRL2_DEEMPH_MASK` is defined as `0x01`, but the preceding constants encode multiple values; if the field is wider than one bit, mask/update semantics may be wrong. `hw_params()` enforces `rate * 256 == sysclk`, so machine drivers must configure exact sysclk beforehand. The dual-role clock API in `set_sysclk()` is subtle: `dir == IN` selects the internal source; `dir != IN` controls SYSCLK output power.

Study notes: this file is DAPM-heavy and demonstrates conditional clock routing via route check callbacks, which is less common than static routing.
