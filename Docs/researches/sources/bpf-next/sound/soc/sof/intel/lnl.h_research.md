# Research: sources/bpf-next/sound/soc/sof/intel/lnl.h

Source group: `group-004389-b341f3f49918`
Grouped report: `Docs/researches/groups/group-004389-b341f3f49918_research.md`

## `sources/bpf-next/sound/soc/sof/intel/lnl.h`
- Purpose/Integration: Small header for Lunar Lake-specific status register offsets and exported helpers used by later generations such as Nova Lake.
- Key symbols/deps/risks/study notes: Defines `LNL_DSP_REG_HFDSC/HFDEC` and prototypes `sof_lnl_set_ops()`, `lnl_dsp_check_sdw_irq()`, `lnl_dsp_disable_interrupts()`, and `lnl_sdw_check_wakeen_irq()`. Low risk by itself; mostly a dependency surface for cross-generation reuse.
