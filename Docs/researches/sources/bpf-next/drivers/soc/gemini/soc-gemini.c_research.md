# Research: sources/bpf-next/drivers/soc/gemini/soc-gemini.c

Source group: `group-003288-3fc48f2d066c`
Grouped report: `Docs/researches/groups/group-003288-3fc48f2d066c_research.md`

## `sources/bpf-next/drivers/soc/gemini/soc-gemini.c`
- Purpose: early Gemini SoC init hook that sets default bus arbitration policy via syscon.
- Important symbols/config: `gemini_soc_init()` as `subsys_initcall`; programs `GEMINI_GLOBAL_ARB1_CTRL` with burst size `0x20` and GMAC0/1 priority bits.
- Dependencies/integration: guarded by `of_machine_is_compatible("cortina,gemini")`; uses syscon/regmap lookup on `cortina,gemini-syscon`.
- Risks/study notes: simple one-shot tuning code with no teardown. It only updates selected burst/priority fields, so other bits are preserved.
