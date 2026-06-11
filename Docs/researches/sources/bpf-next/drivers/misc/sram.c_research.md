# Research: sources/bpf-next/drivers/misc/sram.c

Source group: `group-002311-34176466022f`
Grouped report: `Docs/researches/groups/group-002311-34176466022f_research.md`

## `sources/bpf-next/drivers/misc/sram.c`
- Purpose: generic on-chip SRAM driver that maps SRAM, creates allocatable pools, exports reserved regions via sysfs, and honors DT-described subregions.
- Important symbols: `struct sram_dev`, `struct sram_partition`, reserve parser `sram_reserve_regions()`, partition setup `sram_add_partition()`, top-level probe/remove.
- Core flow: `sram_probe()` maps the SRAM resource unless the SoC config requires reserved-only mapping, optionally creates a default pool, parses child DT nodes into reserved/exported/pool/protect-exec partitions, then runs any SoC-specific init hook.
- Dependencies: `genalloc`, OF address parsing, `device_create_bin_file`, optional syscon/regmap polling for Atmel securam, and helper hooks from `sram-exec.c`.
- Integration role: central allocator/export layer for multiple SRAM use cases: free general pool, reserved named pools, raw read/write bin files, and protected executable pools.
- Risks: overlap detection is only by sorted start offsets; misdescribed DT regions can partially configure state before cleanup. Removing a device with outstanding pool allocations is only logged, not prevented. Exported bin files perform direct `memcpy_{to,from}io()` with only a partition mutex.
- Study notes: the DT contract is the key: child nodes can set `export`, `pool`, `protect-exec`, `label`, and resource bounds. Also note the `map_only_reserved` mode for Tegra, which avoids speculative access into forbidden SRAM gaps.
