# Research: sources/bpf-next/include/linux/pwrseq/consumer.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/pwrseq/consumer.h`
Purpose: consumer-facing API for the power sequencing subsystem. It exports `pwrseq_get()/put()`, `devm_pwrseq_get()`, and `pwrseq_power_on/off()` behind `CONFIG_POWER_SEQUENCING`, with `-ENOSYS` stubs otherwise. Integration is device-to-provider binding glue; study note is that callers must gracefully handle subsystem absence.
