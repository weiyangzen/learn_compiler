# Research: sources/bpf-next/drivers/counter/ftm-quaddec.c

Source group: `group-001214-7c34821f61e1`
Grouped report: `Docs/researches/groups/group-001214-7c34821f61e1_research.md`

## `sources/bpf-next/drivers/counter/ftm-quaddec.c`
Purpose: Counter driver for NXP/Freescale Flex Timer Module quadrature decode mode. Key symbols are low-level MMIO helpers `ftm_read()/ftm_write()`, write-protection helpers, `ftm_quaddec_init()`, prescaler extension callbacks, and static topology objects (`ftm_quaddec_signals`, synapses, counts, `ftm_quaddec_count_ext`). Dependencies include `linux/fsl/ftm.h`, DT `big-endian`, platform resources, and the generic Counter core. Integration role: exposes one quadrature count with two phase signals and a count-level enum extension for prescaler. Risks/study notes: write-protection must be cleared before register updates, enabling/disabling is encoded by register programming rather than a dedicated Counter enable extension, and `count_write()` only accepts zero because hardware reset semantics are restricted.
