# Research: sources/bpf-next/drivers/pcmcia/sa1100_generic.c

Source group: `group-002966-6efa95c1ddca`
Grouped report: `Docs/researches/groups/group-002966-6efa95c1ddca_research.md`

## `sources/bpf-next/drivers/pcmcia/sa1100_generic.c`
Modern generic SA11x0 PCMCIA glue that supports GPIO/regulator-described CF sockets and also dispatches to legacy board init paths when probed with `pdev->id == -1`. Key symbols are `sa11x0_cf_hw_init`, `sa11x0_cf_configure_socket`, `sa11x0_cf_ops`, the legacy init table, and the platform driver probe/remove paths. It depends on `soc_common`, regulator/GPIO consumer APIs, and `sa11xx_base` helper functions. Risks/study notes: the code expects an “optional” Vcc regulator but returns `PTR_ERR()` for `devm_regulator_get_optional()` failures, so missing regulators may fail probe despite the later warning path implying they are tolerated.
