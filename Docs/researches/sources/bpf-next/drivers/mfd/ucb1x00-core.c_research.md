# Research: sources/bpf-next/drivers/mfd/ucb1x00-core.c

Source group: `group-002297-196fcff7733e`
Grouped report: `Docs/researches/groups/group-002297-196fcff7733e_research.md`

## `sources/bpf-next/drivers/mfd/ucb1x00-core.c`
Purpose: Core driver for the UCB1x00/UCB1300 family over the MCP bus. It centralizes register access, GPIO handling, ADC serialization, interrupt demultiplexing, suspend/resume coordination, and registration of internal child drivers.

Important symbols/configuration:
- Global lists `ucb1x00_drivers` and `ucb1x00_devices` plus `ucb1x00_mutex` implement a private bus-like matching layer.
- Exported IO API: `ucb1x00_io_set_dir()`, `ucb1x00_io_write()`, `ucb1x00_io_read()`.
- Exported ADC API: `ucb1x00_adc_enable()`, `ucb1x00_adc_read()`, `ucb1x00_adc_disable()`. ADC use is mutex-serialized and assumes callers operate in sleepable context.
- IRQ core:
  - `ucb1x00_irq()` is the chained parent handler reading `UCB_IE_STATUS` and dispatching `generic_handle_irq()` for 16 child lines.
  - `ucb1x00_irqchip` exposes mask/unmask/type/wake operations backed by `irq_mask`, `irq_ris_enbl`, `irq_fal_enbl`, and `irq_wake`.
  - `ucb1x00_detect_irq()` actively probes which system IRQ the chip is wired to by triggering an ADC interrupt.
- Probe path allocates 16 Linux IRQ descriptors, optionally registers a 10-line gpiochip, and instantiates already-registered `ucb1x00_driver` clients.

Dependencies and integration role:
- Depends on MCP bus support, IRQ core/chained IRQ APIs, gpiolib, PM ops, and its public header.
- Serves as the parent transport/service layer for board/client drivers like the Assabet helper and touchscreen driver.

Risks:
- `ucb1x00_adc_read()` spins with `schedule_timeout(1)` until conversion completes and has no explicit timeout or signal/error path.
- Internal child-driver registration ignores failures in `ucb1x00_register_driver()` / probe loops; list iteration does not aggregate/report per-child failures.
- IRQ probing is intrusive and hardware-specific by nature.
- Suspend/resume restores selected state, but register persistence assumptions are platform-reset dependent.

Study notes:
- This file predates modern MFD frameworks in style; it effectively implements a custom subdevice bus.
- Locking split matters: `adc_mutex` serializes ADC sessions, `io_lock` protects cached GPIO state, `irq_lock` protects child interrupt masks/types.
