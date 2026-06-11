# Research: sources/bpf-next/drivers/extcon/extcon-fsa9480.c

Source group: `group-001284-1dfbef13e74a`
Grouped report: `Docs/researches/groups/group-001284-1dfbef13e74a_research.md`

## `sources/bpf-next/drivers/extcon/extcon-fsa9480.c`
- Purpose: extcon driver for the FSA9480-family micro-USB accessory switch/detector.
- Important symbols: register map constants for DEV_T1/DEV_T2, `cable_types[]` which maps chip device bits to extcon bitsets, `fsa9480_detect_dev()` which diffs old/new device bitmaps, and `fsa9480_irq_handler()`.
- Integration/deps: I2C + regmap, one IRQ, extcon core, DT compatibles `fcs,fsa9480`, `fcs,fsa880`, `ti,tsu6111`.
- Risks/study notes: cable reporting is multi-state and diff-based, so detach/attach ordering is explicit. The driver logs every DEV_T1/DEV_T2 read at `dev_info`, which may be noisy on frequent attach churn. The regmap volatile callback only marks `INT1_MASK` volatile; if caching is enabled elsewhere, other status registers deserve scrutiny.
