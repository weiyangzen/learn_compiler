# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/irq.c

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/irq.c`
Host IRQ controller logic for clear/enable/disable/query plus virtual-IRQ multiplexing across nested controllers and GP-device software IRQ raising. It is integration-critical across GP-device, IFMT, input-system, and selector interrupts; study notes are the hand-maintained nesting tables, single-level nesting assumption, and the suspicious mask construction in `irq_clear_all()` for controllers narrower than `HRT_DATA_WIDTH`.
