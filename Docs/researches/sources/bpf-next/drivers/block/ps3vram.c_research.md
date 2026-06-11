# Research: sources/bpf-next/drivers/block/ps3vram.c

Source group: `group-001067-01978c2285fa`
Grouped report: `Docs/researches/groups/group-001067-01978c2285fa_research.md`

## `sources/bpf-next/drivers/block/ps3vram.c`
- Purpose: exposes a chunk of PS3 GPU video RAM as a block device, using RSX DMA transfers between XDR memory and VRAM plus a software cache.
- Important symbols: `struct ps3vram_priv` owns GPU memory/context handles, mapped control/report regions, FIFO ring pointers, cache metadata, and a serialized bio list. `ps3vram_upload()/download()` build RSX DMA commands. `ps3vram_cache_match()/load()/evict()/flush()` implement a fully associative cache over VRAM pages.
- Dependencies/configuration: tightly coupled to PS3 GPU/HV APIs (`lv1_gpu_*`, `ps3gpu.h`) and hard-coded memory layout constants (`XDR_BUF_SIZE`, FIFO offsets, cache page sizes). Module parameter `size` controls requested VRAM allocation, aligned to MiB.
- Integration role: probe opens the GPU HV device, allocates VRAM/context/XDR mappings, binds DMA channels, initializes the cache, and registers a no-partition block disk named `ps3vram`. I/O enters through `submit_bio` and is processed synchronously one bio at a time.
- Risks: cache replacement is random (`jiffies + counter`) rather than LRU, so locality-sensitive workloads may behave poorly; bio processing is serialized via `bio_list`, limiting concurrency; notifier/ring waits can time out and leave the driver dependent on cleanup/error paths. `/proc/ps3vram` is global and exposes only cache hit/miss counters.
- Study notes: the critical path is `ps3vram_submit_bio()` -> `ps3vram_do_bio()` -> `ps3vram_read()/write()` -> cache lookup -> DMA upload/download on eviction/load. Watch the distinction between cached XDR offsets and VRAM addresses.
