# Research: sources/bpf-next/drivers/message/fusion/mptspi.c

Source group: `group-002284-e4510d47e2e8`
Grouped report: `Docs/researches/groups/group-002284-e4510d47e2e8_research.md`

## `sources/bpf-next/drivers/message/fusion/mptspi.c`
- Purpose: PCI/SCSI host driver for LSI Fusion MPT SPI adapters; bridges MPT firmware messaging to the Linux SCSI SPI transport and device-discovery path.
- Important symbols: `mpt_saf_te` module param toggles forced SAF-TE handling; `mptspi_setTargetNegoParms()` derives width/sync/QAS/IU negotiation from inquiry data, adapter limits, and NVRAM; `mptspi_read_spi_device_pg0()` / `mptspi_write_spi_device_pg1()` read and write firmware SCSI device config pages; `mptspi_qcmd()` gates command submission; `mptspi_probe()` wires the `scsi_host_template`, transport template, message contexts, and optional RAID bus-reset flow.
- Dependencies: Linux SCSI core and SPI transport (`scsi_transport_spi.h`), MPT core/helpers from `mptbase.h` and `mptscsih.h`, PCI, DMA-coherent config-page buffers, workqueues, and MPT event/reset registration.
- Integration role: owns target/lun private objects (`VirtTarget`, `VirtDevice`), maps RAID volumes and RAID components onto SCSI channels, performs domain validation and renegotiation, and exposes transport attributes (`period`, `offset`, `width`, `iu`, `dt`, `qas`, etc.) via `spi_function_template`.
- Risks: negotiation state is partly global (`ioc->spi_data.noQas`) so one mixed-capability device can suppress QAS more broadly; `mptspi_read_parameters()` ignores the return value from `mptspi_read_spi_device_pg0()` and then consumes the buffer; several paths rely on firmware page lengths and adapter state being sane; delayed work revalidates devices after RAID/reset events and depends on stable `hostdata`.
- Study notes: channel `1` is a synthetic RAID-component channel; `mptscsih_quiesce_raid()` brackets DV on RAID members; `mptspi_deny_binding()` blocks SPI transport binding for RAID virtual volumes on channel `0`; IOC reset and resume both trigger renegotiation work.
