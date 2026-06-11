# Research: sources/bpf-next/drivers/pcmcia/pxa2xx_base.c

Source group: `group-002966-6efa95c1ddca`
Grouped report: `Docs/researches/groups/group-002966-6efa95c1ddca_research.md`

## `sources/bpf-next/drivers/pcmcia/pxa2xx_base.c`
Provides the PXA2xx core PCMCIA socket driver: computes controller timing words, installs cpufreq retiming hooks, builds per-socket resource windows, and registers the `pxa2xx-pcmcia` platform driver. Key symbols are the MCXX timing helpers, `pxa2xx_pcmcia_set_timing`, `pxa2xx_drv_pcmcia_add_one`, `pxa2xx_drv_pcmcia_ops`, and probe/remove/resume. It depends on `soc_common.*`, PXA SMEMC APIs, clock/cpufreq infrastructure, and `platform_data` carrying `struct pcmcia_low_level`. Risks/study notes: timing fields are masked rather than range-validated, so out-of-range board timings silently truncate; the `sock` parameters in the low-level timing builders are unused.
