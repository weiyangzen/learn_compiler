# Research: sources/bpf-next/fs/erofs/zutil.c

Source group: `group-003564-fafe221e8bf8`
Grouped report: `Docs/researches/groups/group-003564-fafe221e8bf8_research.md`

## `sources/bpf-next/fs/erofs/zutil.c`
- **Purpose:** Shared utility layer for compressed EROFS: global temporary buffers, reserved-page pool, managed pcluster shrinker, and mounted-superblock registration for reclamation.
- **Important symbols/config:** `z_erofs_get_gbuf()/put_gbuf()`, `z_erofs_gbuf_growsize()`, `__erofs_allocpage()`, `erofs_release_pages()`, `erofs_shrinker_register()/unregister()`, `erofs_init_shrinker()`, global `erofs_global_shrink_cnt`. Module params: `global_buffers`, `reserved_pages`.
- **Dependencies:** Uses per-CPU selection, page allocation/vmap, reserved page recycling, kernel shrinker API, and `z_erofs_shrink_scan()` from `zdata.c`.
- **Integration role:** Supplies common memory-management infrastructure used by compressed read/decompression paths and system-wide reclaim. The shrinker walks all mounted EROFS instances to reclaim cached pclusters fairly.
- **Risks:** Buffer growth and reserved-page accounting are shared global state; partial allocation failures require careful cleanup. Shrinker fairness relies on list rotation and `umount_mutex`; reclaim/umount races are explicitly managed here.
- **Study notes:** The global buffer pool and shrinker are separate concerns in one file. For read-path behavior, `__erofs_allocpage()` and `erofs_release_pages()` matter most; for cache reclamation, focus on the mounted-superblock list and `erofs_shrink_scan()` loop.
