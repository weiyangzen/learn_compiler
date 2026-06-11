# Research: sources/bpf-next/drivers/net/wireless/st/cw1200/hwbus.h

Source group: `group-002912-9586cfbea51f`
Grouped report: `Docs/researches/groups/group-002912-9586cfbea51f_research.md`

## `sources/bpf-next/drivers/net/wireless/st/cw1200/hwbus.h`
- Defines the transport abstraction between the shared CW1200 core and bus-specific frontends.
- `struct hwbus_ops` is the key symbol: copy from/to I/O, lock/unlock, transfer alignment, and suspend power-management callback.
- Also exposes `cw1200_irq_handler()` and `__cw1200_irq_enable()` for transport IRQ plumbing.
- Integration role: SDIO and SPI instantiate this vtable; `hwio.c`, `fwio.c`, `bh.c`, and PM code consume it.
- Study note: the comment on `__cw1200_irq_enable()` matters because callers must already hold the bus lock.
