# Research: sources/bpf-next/sound/soc/intel/boards/sof_realtek_common.c

Source group: `group-004361-e6c79afffce2`
Grouped report: `Docs/researches/groups/group-004361-e6c79afffce2_research.md`

## `sources/bpf-next/sound/soc/intel/boards/sof_realtek_common.c`
- Purpose: Shared helper library for multiple Realtek speaker codecs/amps: RT1011, RT1015/RT1015P, RT1308, and RT1019P.
- Important symbols/config: `get_num_codecs()` drives runtime selection; RT1011 supports 2- or 4-speaker arrangements with codec-conf variants and per-codec PLL/sysclk/TDM programming; RT1015P is a simplified auto-mode stereo amp helper; RT1015 configures PLL/sysclk/TDM from BCLK; RT1308 programs PLL/sysclk from MCLK; RT1019P is a simple 2-speaker route helper.
- Dependencies/integration: Exported helper functions mutate caller card/link structures. Uses `sof_dai_get_bclk()`/`sof_dai_get_mclk()`, Intel CPU-family checks, and codec-specific headers.
- Risks/study notes: Several helpers depend on ACPI device counts and platform family for routing/prefix compatibility. Some helpers only log invalid codec counts instead of failing immediately, so callers should inspect resulting `num_codecs`/`num_configs`.
