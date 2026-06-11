# Research: sources/bpf-next/drivers/hid/intel-thc-hid/intel-thc/intel-thc-dev.c

Source group: `group-001871-3afe39770e8a`
Grouped report: `Docs/researches/groups/group-001871-3afe39770e8a_research.md`

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-thc/intel-thc-dev.c`
Purpose: main Intel THC device-control layer. It creates the MMIO-backed `regmap`, clears/reset hardware state, exposes PIO accessors, configures interrupts/LTR/port mode, programs SPI/I2C transport settings, and handles THC interrupt decoding.

Important symbols/configuration: `thc_dev_init()`, `thc_clear_state()`, PIO helpers (`prepare_pio()`, `pio_start()`, `pio_wait()`, `pio_complete()`), exported TIC PIO APIs, `thc_interrupt_config()`, `thc_interrupt_handler()`, `thc_port_select()`, `thc_spi_*_config()`, I2C sub-IP helpers, and I2C Rx tuning (`thc_i2c_set_rx_max_size()`, `thc_i2c_set_rx_int_delay()`).

Dependencies: Linux `regmap`, MMIO accessors, wait queues, mutexes, bitfield helpers, and register/bit definitions from [`intel-thc-hw.h`](#) plus DMA context from [`intel-thc-dma.c`](#). It also depends on `struct thc_device` from [`intel-thc-dev.h`](#).

Integration role: this is the central hardware-facing API exported under namespace `INTEL_THC`; higher-level THC HID transport code will use it to select SPI/I2C mode, move data via PIO or DMA, manage power/LTR, and translate IRQs into driver-level interrupt flags.

Risks: `thc_clear_state()` resets `THC_M_PRT_SWINT_CNT_1_OFFSET` twice and never touches `THC_M_PRT_SWINT_CNT_2_OFFSET`, which looks like a likely copy/paste bug. `thc_i2c_subip_init()` allocates `dev->i2c_subip_regs` with `sizeof(i2c_subip_regs)`, which is correct only because `i2c_subip_regs` is a file-scope array; refactoring that symbol could silently break sizing. `thc_interrupt_handler()` returns early on several interrupt classes, so callers must not assume all pending sources are drained in one pass.

Study notes: the PIO path is serialized with `thc_bus_lock` and uses SW sequencing registers; DMA completion and PIO completion are intentionally separate interrupt classes. SPI frequency programming includes hardware-specific “half divider” and clock inversion quirks. I2C sub-IP access is tunneled through THC PIO opcodes, not direct MMIO to the I2C block.
