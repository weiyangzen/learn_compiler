# Research: sources/bpf-next/sound/soc/codecs/adau-utils.c

Source group: `group-004269-06f6c5db5395`
Grouped report: `Docs/researches/groups/group-004269-06f6c5db5395_research.md`

## `sources/bpf-next/sound/soc/codecs/adau-utils.c`
Shared helper `adau_calc_pll_cfg()` computes the 5-byte ADAU PLL programming sequence from input/output clocks, handling integer and fractional ratios via `gcd()` reduction and rejecting out-of-range `r/n/m/div` values. This is reused by ADAU1372/1373 and is worth studying because PLL correctness is centralized here; callers must provide sane nonzero inputs when `freq_out` is nonzero.
