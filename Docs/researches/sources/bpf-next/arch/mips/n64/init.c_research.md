# Research: sources/bpf-next/arch/mips/n64/init.c

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/n64/init.c`
- Purpose: Nintendo 64 board init, simple device registration, framebuffer bring-up, memory sizing, and timer frequency.
- Important symbols/config: defines system IRQ names; `prom_init()` only initializes cmdline; `n64_platform_init()` registers `n64audio`, `n64cart`, `n64joy`, allocates a 64-byte-aligned framebuffer, programs RDP/video registers from `ntsc_320[]`, and registers a `simple-framebuffer`; `plat_mem_setup()` fixes `iomem_resource` and adds 8 MiB RAM; `plat_time_init()` sets `mips_hpt_frequency`.
- Dependencies/integration: uses platform devices rather than DT, directly pokes memory-mapped N64 hardware, and depends on `virt_to_phys()` for framebuffer placement.
- Risks/study notes: the framebuffer programming path is very hardware-specific and assumes NTSC 320x240 mode. Memory is hard-coded to 8 MiB in this visible subset.
