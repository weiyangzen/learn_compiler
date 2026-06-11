# Research: sources/bpf-next/drivers/tty/serial/sc16is7xx.c

Source group: `group-003387-bb41c80e4280`
Grouped report: `Docs/researches/groups/group-003387-bb41c80e4280_research.md`

## `sources/bpf-next/drivers/tty/serial/sc16is7xx.c`
- Purpose: common serial-core driver for NXP SC16IS74x/75x/76x UART expanders, independent of SPI vs I2C transport. It implements `uart_ops`, chip reset/probe/remove, IRQ/poll handling, GPIO exposure, RS485, and regmap policy.
- Important symbols/configuration: large register/bitfield map for the device; `struct sc16is7xx_one` is per-UART state, `struct sc16is7xx_port` is per-chip state; `sc16is7xx_uart` registers `ttySC*`; exported `sc16is74x_devtype`...`sc16is762_devtype`; exported `sc16is7xx_regcfg`, `sc16is7xx_probe/remove`, DT match table, and regmap port helpers.
- Key mechanics: transport access is abstracted through regmap helpers; `sc16is7xx_regs_lock/unlock()` serialize access to special/enhanced register banks by changing `LCR` and bypassing regcache; TX, modem-line polling, and deferred register updates run on a dedicated `kthread_worker`; IRQ mode falls back to polling if no IRQ is available.
- Dependencies: Linux serial core (`uart_port`, `uart_ops`, tty flip helpers), regmap, kthread work, clk, device properties, optional gpiolib, RS485 support from serial core.
- Integration role: this is the reusable core used by the transport frontends. Frontends supply per-port regmaps and an IRQ number, then this file owns UART registration, runtime behavior, and chip-specific policy.
- Risks: many raw `regmap_*` calls ignore return codes, so bus faults mostly surface indirectly; shared-address-bank access is fragile and relies on consistent locking discipline; modem status is partly polled (`ms_work`) even with interrupts, which can hide timing assumptions; IRQ handler always returns `IRQ_HANDLED`, so shared-line noise relies on threaded filtering rather than top-half rejection.
- Study notes: trace `sc16is7xx_probe()` → `sc16is7xx_setup_channel()` → `uart_add_one_port()` for bring-up, then `sc16is7xx_startup()`, `sc16is7xx_port_irq()`, `sc16is7xx_handle_rx()/handle_tx()` for runtime behavior. The register-bank comments explain most of the driver’s locking design.
