# Research: sources/bpf-next/drivers/soc/apple/sart.c

Source group: `group-003285-2febf5924e39`
Grouped report: `Docs/researches/groups/group-003285-2febf5924e39_research.md`

## `sources/bpf-next/drivers/soc/apple/sart.c`
- Purpose: driver for Apple SART DMA allowlist hardware, exposing APIs to add/remove physical ranges that selected devices may DMA to.
- Important symbols: `struct apple_sart_ops` abstracts three hardware versions; exported `devm_apple_sart_get()`, `apple_sart_add_allowed_region()`, `apple_sart_remove_allowed_region()`; shutdown clears non-protected entries.
- Dependencies/config: platform/of device, consumer phandle `"apple,sart"`, device links, MMIO register programming.
- Integration role: shared DMA filtering service for consumers such as NVMe-related coprocessor drivers.
- Risks: `sart_set_entry()` shifts `paddr` by `size_shift` and `size` by `paddr_shift`; in visible code those shifts are equal for all current variants, but the implementation assumes that symmetry.
- Study notes: bootloader-programmed entries are preserved via `protected_entries`, so driver-managed regions only use the remaining slots.
