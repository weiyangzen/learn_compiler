# Research: sources/bpf-next/drivers/gpu/nova-core/fb.rs

Source group: `group-001849-1ba715252792`
Grouped report: `Docs/researches/groups/group-001849-1ba715252792_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/fb.rs`
- Purpose: framebuffer-support utilities: sysmem flush page registration and computation of reserved VRAM layout used during GSP boot.
- Important symbols: `SysmemFlush`, `FbRange`, `FbLayout` with `fb`, `vga_workspace`, `frts`, `boot`, `elf`, `wpr2_heap`, `wpr2`, `heap`, `vf_partition_count`.
- Dependencies: FB HAL, firmware `GspFirmware`, chipset-specific heap sizing (`gsp::LibosParams`), BAR0 register reads.
- Integration role: runs early in GPU bring-up to establish memory-coherency support and carve a firmware-specific VRAM layout that later gets encoded into `GspFwWprMeta`.
- Risks: layout arithmetic is dense and alignment-sensitive; underflow/overlap protection is mostly implicit. `SysmemFlush::unregister` must be called manually before drop, or hardware may keep using freed memory.
- Study notes: follow `FbLayout::new` top-down; each region is placed below the prior reserved area, aligned to hardware requirements.
