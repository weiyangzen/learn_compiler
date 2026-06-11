# Research: sources/bpf-next/fs/pstore/ram_core.c

Source group: `group-003654-7c32b4f5f79d`
Grouped report: `Docs/researches/groups/group-003654-7c32b4f5f79d_research.md`

## `sources/bpf-next/fs/pstore/ram_core.c`
- Purpose: provides the low-level persistent RAM circular-buffer implementation, including optional Reed-Solomon ECC and physical-memory mapping.
- Important symbols: on-media/in-RAM header `struct persistent_ram_buffer`; buffer mutators `buffer_start_add()`, `buffer_size_add()`, `persistent_ram_write*()`; ECC helpers `persistent_ram_init_ecc()`, `persistent_ram_update_ecc()`, `persistent_ram_ecc_old()`; mapping helpers `persistent_ram_vmap()`, `persistent_ram_iomap()`, `persistent_ram_new()`.
- Dependencies/config: uses RSLIB, vmalloc/ioremap/vmap, atomic counters, and `persistent_ram_zone` from `ram_internal.h`.
- Integration role: reusable storage primitive used by `ram.c`; defines the actual ring-buffer and ECC semantics of ramoops records.
- Risks: wraparound math, mixed atomic/spinlock updates, and ECC-space subtraction from usable buffer size are all easy sources of corruption; `persistent_ram_write_user()` updates ECC even if user copy partially fails.
- Study notes: ABI-relevant layout is header `sig/start/size` followed by data and trailing ECC bytes; `persistent_ram_save_old()` linearizes the ring for later readers.
