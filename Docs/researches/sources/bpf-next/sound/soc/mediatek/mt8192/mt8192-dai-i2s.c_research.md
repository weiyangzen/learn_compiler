# Research: sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-dai-i2s.c

Source group: `group-004371-27ea7cf99c5b`
Grouped report: `Docs/researches/groups/group-004371-27ea7cf99c5b_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-dai-i2s.c`
- Implements all I2S-family digital links plus the special Connsys I2S capture path, including DAI definitions, DAPM routes, per-port state, MCLK/APLL selection, optional low-jitter mode, tinyconn routing, and clock-sharing support.
- Important symbols: `struct mtk_afe_i2s_priv` stores per-port rate, low-jitter flag, sharing relationship, and MCLK state; `mtk_dai_i2s_config()` writes the port-specific `AFE_I2S_CON*` register; `mtk_dai_i2s_set_sysclk()` validates/exported MCLK requests against available APLLs; `mt8192_dai_i2s_set_share()` links two ports so one can reuse another’s clocking.
- Dependencies: local clock/GPIO helpers, rate-transform helpers, interconnection IDs, ALSA DAPM dynamic route callbacks, and Connsys ASRC registers.
- Integration role: this file is the main digital serial bus block for external codecs and other data sources/sinks. It consumes the clock framework heavily through APLL and MCK DAPM supplies.
- Risks: behavior is string-name driven in several helpers (`get_i2s_id_by_name()`, `strstr`-based event register selection), which is fragile if widget/control names change; `mt8192_dai_i2s_set_share()` does no cycle/conflict validation; MCLK/HD/APLL conditional routing depends on state written earlier into `dai_priv[]`.
- Study note: “share” logic is implemented in DAPM route predicates, not just in hw_params, so clock enable and low-jitter supply decisions can follow the linked port automatically.
