# Research: sources/bpf-next/drivers/i2c/busses/i2c-amd-asf-plat.c

Source group: `group-001906-1e1ab6e3a03c`
Grouped report: `Docs/researches/groups/group-001906-1e1ab6e3a03c_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-amd-asf-plat.c`
Purpose: AMD Alert Standard Format platform driver layered on top of PIIX4-style SMBus hardware. It supports outbound block writes and inbound target/slave reception through ASF-specific registers, plus delayed-work processing of target data.

Important symbols: `struct amd_asf_dev`, `amd_asf_process_target()`, target setup helpers (`amd_asf_update_ioport_target`, `amd_asf_update_mmio_target`, `amd_asf_setup_target`), transfer path `amd_asf_xfer()`, and slave registration hooks. Dependencies: private `i2c-piix4.h` symbols such as `piix4_transaction()` and `sb800_mmio_cfg`, platform IO/MEM/IRQ resources, delayed work, and slave-event callbacks. Integration role: extends the PIIX4/SB800 family with ASF/MCTP-oriented master+target behavior rather than implementing a standalone controller. Risks/study notes: receive-side processing intentionally ignores `i2c_slave_event()` return values in workqueue context; read transfers are explicitly unsupported; the driver toggles shared MMIO/port state around each master transaction, so coupling to the underlying PIIX4 driver is strong.
