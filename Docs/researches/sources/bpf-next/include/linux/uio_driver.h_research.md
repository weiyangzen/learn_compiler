# Research: sources/bpf-next/include/linux/uio_driver.h

Source group: `group-003820-e9cb1968c80b`
Grouped report: `Docs/researches/groups/group-003820-e9cb1968c80b_research.md`

## `sources/bpf-next/include/linux/uio_driver.h`
Purpose: public kernel interface for UIO drivers exposing device memory/ports/interrupts to userspace. Important symbols: `struct uio_mem`, `struct uio_port`, `struct uio_device`, `struct uio_info`, registration helpers `uio_register_device` / `devm_uio_register_device`, and enums encoded as `UIO_IRQ_*`, `UIO_MEM_*`, `UIO_PORT_*`. Dependencies are driver core, fs, and interrupt infrastructure; the header binds low-level device resources to the UIO core’s sysfs/device-node model. Risk: driver authors must choose correct `memtype`/IRQ semantics and respect the note that `UIO_MEM_DMA_COHERENT` is legacy-only.
