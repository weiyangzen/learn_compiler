# Research: sources/bpf-next/fs/btrfs/volumes.h

Source group: `group-003550-f6aaa663d37b`
Grouped report: `Docs/researches/groups/group-003550-f6aaa663d37b_research.md`

## `sources/bpf-next/fs/btrfs/volumes.h`
- Purpose: core Btrfs device/chunk mapping header. It defines raid/profile constants, device and filesystem-device state, logical-to-physical mapping structures, and the public entry points for chunk/device management.
- Important symbols: `BTRFS_STRIPE_LEN` and related shift/mask helpers; `enum btrfs_raid_types` plus compile-time sanity checks tying on-disk profile bits to in-memory indices; `struct btrfs_device`, `struct btrfs_fs_devices`, `struct btrfs_io_context`, `struct btrfs_chunk_map`, `struct btrfs_raid_attr`, `struct btrfs_balance_control`, `struct btrfs_dev_lookup_args`.
- Concurrency/configuration: 32-bit SMP/PREEMPTION builds get special `BTRFS_DEVICE_GETSET_FUNCS()` wrappers using seqcount or preemption disable to read/write 64-bit device counters safely; device stats updates use atomic ops plus memory-order comments.
- Dependencies: Linux block layer, list/rbtree/kobject/completion/refcount primitives, Btrfs UAPI structs/flags, and internal headers such as `extent-io-tree.h` and `fs.h`.
- Integration role: this is the shared contract for implementations in the volume/chunk/zoned/device-replace paths. Callers use it to map bios, manage devices, inspect RAID layout, update per-profile availability, and handle zoned/multi-device bookkeeping.
- Risks/study notes: many fields are lock-context sensitive (`device_list_mutex`, `chunk_mutex`, `uuid_mutex`, per-profile spinlock); several state bits encode subtle lifecycle states; `btrfs_io_context`’s replace/full-stripe semantics are easy to misuse; RAID index/profile mapping is tightly coupled to on-disk flag layout.
