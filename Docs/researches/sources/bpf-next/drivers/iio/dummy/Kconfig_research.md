# Research: sources/bpf-next/drivers/iio/dummy/Kconfig

Source group: `group-001944-d1a8052126d5`
Grouped report: `Docs/researches/groups/group-001944-d1a8052126d5_research.md`

## `sources/bpf-next/drivers/iio/dummy/Kconfig`
Kconfig for the dummy IIO example stack: `IIO_SIMPLE_DUMMY` is the main software-device example, `IIO_SIMPLE_DUMMY_EVENTS` layers fake interrupt events through `IIO_DUMMY_EVGEN`, and `IIO_SIMPLE_DUMMY_BUFFER` adds triggered-buffer support via kfifo and trigger infrastructure. Integration-wise this file defines the feature graph and compile-time stubs used in headers; the main study note is that event and buffer code paths are intentionally optional and isolated behind config guards.
