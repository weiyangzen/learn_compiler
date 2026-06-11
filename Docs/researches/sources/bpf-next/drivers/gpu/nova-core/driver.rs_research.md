# Research: sources/bpf-next/drivers/gpu/nova-core/driver.rs

Source group: `group-001849-1ba715252792`
Grouped report: `Docs/researches/groups/group-001849-1ba715252792_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/driver.rs`
- Purpose: top-level PCI driver for Nova Core; probes NVIDIA display-class PCI devices, sets DMA state, maps BAR0, constructs `Gpu`, and registers an auxiliary child device.
- Important symbols: `NovaCore`, `AUXILIARY_ID_COUNTER`, `BAR0_SIZE = 16 MiB`, `GPU_DMA_BITS = 47`, PCI ID table matching NVIDIA VGA/3D class devices, `probe`/`unbind`.
- Dependencies: kernel PCI, DMA mask APIs, auxiliary bus registration, and internal `Gpu`.
- Integration role: entry point from kernel PCI enumeration into the Nova runtime; creates auxiliary device `"nova-drm"` for later functionality split.
- Risks: class-based PCI matching is broad and may probe unsupported NVIDIA devices until `Gpu::new` rejects them. Auxiliary IDs are monotonic and never recycled.
- Study notes: `Gpu::new` is where real chipset support is enforced; this file just gets the device to a usable MMIO/DMA baseline.
