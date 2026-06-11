# Research: sources/bpf-next/sound/soc/samsung/bells.c

Source group: `group-004382-9736b41d1cac`
Grouped report: `Docs/researches/groups/group-004382-9736b41d1cac_research.md`

## `sources/bpf-next/sound/soc/samsung/bells.c`
Purpose: Bells machine-driver family for three Wolfson codec topologies (`WM2200`, `WM5102`, `WM5110`) plus DSP/baseband/sub links. Key symbols: `struct bells_drvdata`, `bells_set_bias_level[_post]()`, `bells_late_probe()`, the three `bells_dai_*` arrays, and `bells_cards[]`. Dependencies/integration: tightly coupled to Wolfson/Arizona codec clocks/FLLs, fixed platform device IDs, and multiple codec DAI names (`wm0010`, `wm1250`, `wm9081`). Risks/study notes: behavior branches on `card->num_rtd` to decide whether extra links exist; card selection by `pdev->id` assumes platform registration order/IDs are correct.
