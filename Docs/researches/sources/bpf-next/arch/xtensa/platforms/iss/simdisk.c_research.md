# Research: sources/bpf-next/arch/xtensa/platforms/iss/simdisk.c

Source group: `group-000959-6926c6a59aea`
Grouped report: `Docs/researches/groups/group-000959-6926c6a59aea_research.md`

## `sources/bpf-next/arch/xtensa/platforms/iss/simdisk.c`
- Purpose: simulator-only block driver exposing up to `MAX_SIMDISK_COUNT` RAMless disks backed by host files via `simc_*` calls; also exposes `/proc/simdisk/<n>` control files for attach/detach.
- Important symbols/config: `struct simdisk` holds filename, `spinlock_t`, `gendisk`, proc entry, user count, size, host fd. Module params `simdisk_count` and callback-based repeated `filename` inputs seed disks at init. Fixed major/minor policy is `SIMDISK_MAJOR 240`, `SIMDISK_MINORS 1`.
- Dependencies: Linux block layer (`blk_alloc_disk`, `add_disk`, `bio`, `block_device_operations`), procfs, uaccess helpers, and simulator ABI from `<platform/simcall.h>` (`simc_open/read/write/lseek/close`, `errno`).
- Integration role: `simdisk_submit_bio()` maps BIO segments and forwards sector I/O through `simdisk_transfer()`. `simdisk_attach()/detach()` manage host-file lifecycle and capacity. `module_init/exit` register the block major, allocate devices, and populate procfs.
- Risks/study notes: locking is coarse and held across host I/O; beyond-end I/O is only logged, not surfaced as BIO failure; `simc_lseek()` return values are not validated during transfers; init path ignores per-disk setup/attach failures and continues; procfs writes detach first, so failed reattach can leave a disk intentionally empty.
