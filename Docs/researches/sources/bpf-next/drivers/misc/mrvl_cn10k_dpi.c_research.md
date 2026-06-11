# Research: sources/bpf-next/drivers/misc/mrvl_cn10k_dpi.c

Source group: `group-002308-daba3d22370e`
Grouped report: `Docs/researches/groups/group-002308-daba3d22370e_research.md`

## `sources/bpf-next/drivers/misc/mrvl_cn10k_dpi.c`
- Purpose: Marvell Octeon CN10K DPI PF driver exposing device configuration via misc ioctls and servicing PF↔VF mailbox setup for queue initialization.
- Important symbols: extensive MMIO register/bitfield macros, mailbox parsers `DPI_MBOX_*`, data structs `dpipf`, `dpipf_vf`, `dpi_mbox`, ioctl handlers `dpi_mps_mrrs_config()` and `dpi_engine_config()`, probe/remove, IRQ init.
- Dependencies: PCI, miscdevice, SR-IOV helper, MSI-X, UAPI `mrvl_cn10k_dpi.h`.
- Integration role: initializes PF global registers, allocates mailbox state per VF, services mailbox interrupts to configure per-VF queue resources, and exposes PF-side tuning knobs to userspace through `/dev/<KBUILD_MODNAME>`.
- Mailbox flow: IRQ on vector `0x75` schedules per-VF work; work reads VF request registers, validates VF ID, applies queue open/close via `queue_config()`, and writes ACK/NACK.
- Risks: queue open v1/v2 differ in `csize` interpretation; mailbox worker treats `msg.word_l == (u64)-1` as invalid sentinel; many hardware limits are validated but there is little synchronization beyond per-mailbox mutex; probe error path after `misc_register()` failure does not explicitly undo IRQ vector action beyond devm cleanup.
- Study notes: `dpi_init()` defaults engine FIFOs, DMA control, EBUS MRRS/MPS, and FIFO threshold; user ioctls only tune MPS/MRRS and engine buffer/MOLR, not VF queue lifecycle.
