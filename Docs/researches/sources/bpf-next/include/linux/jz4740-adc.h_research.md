# Research: sources/bpf-next/include/linux/jz4740-adc.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/jz4740-adc.h`
- Purpose: interface for JZ4740 ADC MFD subdevices to update shared ADC configuration bits.
- Important symbols: `jz4740_adc_set_config()`, config masks like `JZ_ADC_CONFIG_SPZZ`, `*_MASK`, and field builders like `JZ_ADC_CONFIG_DNUM()`, `JZ_ADC_CONFIG_SAMPLE_NUM()`, `JZ_ADC_CONFIG_CLKDIV()`.
- Dependencies: `struct device`; uses `BIT()` and `uint32_t` types expected from broader kernel includes.
- Integration role: lets child drivers coordinate writes to the shared ADC config register without open-coding register layout.
- Risks: visible macro `JZ_ADC_CONFIG_XYZ_OFFSET(dnum)` expands `xyz`, not `dnum`; from this snippet that looks like a typo/bug that would either fail to compile or silently use an unintended identifier.
- Study notes: masks/builders imply a classic shared register interface where callers must preserve unrelated fields via `mask`/`val`.
