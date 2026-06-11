# Research: sources/bpf-next/drivers/iio/dummy/Makefile

Source group: `group-001944-d1a8052126d5`
Grouped report: `Docs/researches/groups/group-001944-d1a8052126d5_research.md`

## `sources/bpf-next/drivers/iio/dummy/Makefile`
Build wiring for the dummy subsystem: `iio_dummy.o` is a composite object from `iio_simple_dummy.o` plus optional event and buffer pieces, and `iio_dummy_evgen.o` is built separately when `CONFIG_IIO_DUMMY_EVGEN` is enabled. The main integration role is showing how the example driver is split into reusable feature units rather than a single translation unit.
