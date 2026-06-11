# Research: sources/bpf-next/drivers/pcmcia/sa11xx_base.c

Source group: `group-002966-6efa95c1ddca`
Grouped report: `Docs/researches/groups/group-002966-6efa95c1ddca_research.md`

## `sources/bpf-next/drivers/pcmcia/sa11xx_base.c`
SA11xx core timing/resource code: computes MECR wait-state fields, hooks cpufreq changes, creates static resource windows, and exposes `sa11xx_drv_pcmcia_probe/add_one/ops`. Key symbols are `sa1100_pcmcia_set_mecr`, `sa1100_pcmcia_set_timing`, `sa1100_pcmcia_show_timing`, and the `sa11xx_drv_pcmcia_*` exports. It depends on `soc_common` for socket registration and on the `MECR` macros/helpers from `sa11xx_base.h`. Risks/study notes: timing is updated under `local_irq_save` with direct register writes, so board-specific timing callbacks must be correct; resource layout mirrors the PXA path and is shared by many legacy boards.
