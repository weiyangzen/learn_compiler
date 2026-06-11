# Research: sources/bpf-next/drivers/virtio/virtio_mmio.c

Source group: `group-003509-8f1647ccdd94`
Grouped report: `Docs/researches/groups/group-003509-8f1647ccdd94_research.md`

## `sources/bpf-next/drivers/virtio/virtio_mmio.c`
- Purpose: transport driver for virtio devices exposed as MMIO platform devices, supporting static platform entries, DT/ACPI discovery, and optional command-line instantiation.
- Important symbols/config:
  - `struct virtio_mmio_device` stores embedded `virtio_device`, `platform_device`, MMIO base, and transport version.
  - `virtio_mmio_config_ops` provides config/queue/status/shm callbacks.
  - `VIRTIO_MMIO_VRING_ALIGN` is fixed to `PAGE_SIZE`.
  - Optional `CONFIG_VIRTIO_MMIO_CMDLINE_DEVICES` adds `device=` parameter parsing and dynamic `platform_device` registration.
- Dependencies: platform bus, DT/ACPI matching, MMIO register ABI from `uapi/linux/virtio_mmio.h`, `virtio_ring`, DMA API, IRQ core.
- Integration role:
  - `virtio_mmio_probe()` validates magic/version/device-id, sets DMA masks, wires config ops, then registers the embedded virtio device.
  - `vm_find_vqs()` requests the shared IRQ and allocates queues via `vm_setup_vq()`.
  - Version 1 uses legacy PFN-style queue setup; version 2 uses split 64-bit descriptor/avail/used addresses and `QUEUE_READY`.
  - Interrupts multiplex config change and vring notifications.
- Risks:
  - `vm_get()`/`vm_set()` only support lengths 1/2/4/8 and `BUG()` otherwise.
  - Version 1 queue PFNs must fit in 32 bits; high-memory guests can fail queue setup.
  - Shared IRQ plus per-device queue walk can be noisy under interrupt storms.
  - Command-line parser accepts raw physical/IRQ inputs; malformed or overlapping entries are user risk.
- Study notes: compare version-1 vs version-2 queue activation paths, then inspect `vm_interrupt()` and the `find_vqs`/`del_vqs` lifecycle.
