# Research: sources/bpf-next/drivers/iio/dummy/iio_simple_dummy.h

Source group: `group-001944-d1a8052126d5`
Grouped report: `Docs/researches/groups/group-001944-d1a8052126d5_research.md`

## `sources/bpf-next/drivers/iio/dummy/iio_simple_dummy.h`
Shared state/config header for the dummy driver, defining `struct iio_dummy_state`, event/buffer function prototypes or compile-time stubs, and the scan-index enum used by buffer code. Integration-wise it is the coupling point between core, event, and buffer files; the key study note is how config guards keep callers simple while still compiling out optional features cleanly.
