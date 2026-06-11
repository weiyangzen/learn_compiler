# Research: sources/bpf-next/drivers/iio/multiplexer/Kconfig

Source group: `group-001958-4dcff0620bef`
Grouped report: `Docs/researches/groups/group-001958-4dcff0620bef_research.md`

## `sources/bpf-next/drivers/iio/multiplexer/Kconfig`
- Purpose/integration: Kconfig entry for the generic IIO multiplexer driver.
- Key symbols/config: `config IIO_MUX` builds the `iio-mux` module and selects the generic `MULTIPLEXER` framework.
- Risks/study notes: no runtime logic here; the important integration fact is the dependency on the mux subsystem, not on a specific sensor class.
