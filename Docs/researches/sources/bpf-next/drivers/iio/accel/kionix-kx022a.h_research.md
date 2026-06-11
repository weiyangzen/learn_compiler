# Research: sources/bpf-next/drivers/iio/accel/kionix-kx022a.h

Source group: `group-001922-57509eda8274`
Grouped report: `Docs/researches/groups/group-001922-57509eda8274_research.md`

## `sources/bpf-next/drivers/iio/accel/kionix-kx022a.h`
Shared Kionix header carrying register definitions, chip IDs, FIFO limits, bit masks, `struct kx022a_chip_info`, and declarations for the shared probe routine plus exported chip descriptors. Integration role: it is the contract between transport stubs and `kionix-kx022a.c`, especially via chip-specific register addresses and `get_fifo_bytes_available()` callback hooks. Study note: the header documents the chip-info fields clearly, which is useful because many chips share one core but differ in register layout, FIFO semantics, scale tables, and identity registers.
