# Research: sources/bpf-next/drivers/platform/raspberrypi/vchiq-interface/vchiq_arm.c

Source group: `group-003075-0a0b19d9d664`
Grouped report: `Docs/researches/groups/group-003075-0a0b19d9d664_research.md`

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-interface/vchiq_arm.c`
- Purpose: ARM-side/platform-facing VCHIQ management: DMA slot allocation, firmware bootstrap, IRQ handling, instance lifecycle, completion routing, bulk transfer wrappers, and keepalive/use-count logic.
- Key symbols: `vchiq_platform_init()`, `vchiq_initialise()/shutdown()/connect()`, `service_callback()`, `vchiq_blocking_bulk_transfer()`, `vchiq_use_internal()/release_internal()`, keepalive thread `vchiq_keepalive_thread_func()`.
- Dependencies: Raspberry Pi firmware mailbox property `RPI_FIRMWARE_VCHIQ_INIT`, platform IRQ/MMIO resources, core helpers from `vchiq_core.h`, custom bus/debugfs/cdev layers.
- Integration role: bridges platform resources and firmware into the generic VCHIQ core state, exposes exported APIs used by char-device and bus clients, and registers a synthetic `bcm2835-audio` VCHIQ child device.
- Risks: deferred callback array has a fixed `VCHIQ_DRV_MAX_CALLBACKS`; bulk waiter reuse path explicitly notes a suspect pointer-vs-DMA comparison; keepalive thread exists even though comment says Raspberry Pi does not use the feature.
- Study notes: `vchiq_platform_info` currently matters mainly for cache-line size, which feeds fragment handling in bulk RX; `vchiq_add_connected_callback()` is the hook for non-discoverable child services that must wait until core connection.
