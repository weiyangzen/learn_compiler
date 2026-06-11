# Research: sources/bpf-next/drivers/gpio/gpio-mpsse.c

Source group: `group-001311-42bd275c6693`
Grouped report: `Docs/researches/groups/group-001311-42bd275c6693_research.md`

## `sources/bpf-next/drivers/gpio/gpio-mpsse.c`
- Purpose: USB GPIO driver for FTDI MPSSE-capable devices, with 16 GPIOs across two 8-bit banks and polling-based edge IRQ emulation.
- Important symbols/configuration: `struct mpsse_priv`; USB bulk helpers `mpsse_write()`/`mpsse_read()`; bank commands `SET_BITS_CMD`/`GET_BITS_CMD`; quirk table with per-pin names and valid direction masks; worker-based polling in `gpio_mpsse_poll()`.
- Dependencies/integration: USB driver; enters MPSSE mode through vendor control requests; uses `gpio_chip` valid-mask hooks and `gpio_irq_chip` with no hardware parent IRQ.
- Risks/study notes: IRQ support is synthetic and polling-based (`MPSSE_POLL_INTERVAL = 1 ms`), so latency and edge loss are possible; worker lifecycle is complex and synchronized through both mutexes and a raw-spinlocked list; direction/input capability can be per-device constrained by quirks.
