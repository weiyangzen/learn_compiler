# Research: sources/bpf-next/drivers/nvmem/rmem.c

Source group: `group-002939-02b4062927b4`
Grouped report: `Docs/researches/groups/group-002939-02b4062927b4_research.md`

## `sources/bpf-next/drivers/nvmem/rmem.c`
Exposes reserved memory as an NVMEM device, with optional format-specific validation for Mobileye EyeQ5 bootloader config blobs. Core logic is `rmem_read()` which `memremap()`s the reserved region on each access, and `rmem_eyeq5_checksum()` which checks `RMEM_EYEQ5_MAGIC`, header size bounds, and trailing CRC32 before registration. Integration depends on `of_reserved_mem_lookup()` and optional `match_data->checksum`; risk is deliberate per-read remapping overhead and total-file checksum reads into `kmalloc(header.size)`.
