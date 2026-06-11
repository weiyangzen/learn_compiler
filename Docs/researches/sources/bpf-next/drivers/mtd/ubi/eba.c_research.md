# Research: sources/bpf-next/drivers/mtd/ubi/eba.c

Source group: `group-002349-47b1f071bb1a`
Grouped report: `Docs/researches/groups/group-002349-47b1f071bb1a_research.md`

## `sources/bpf-next/drivers/mtd/ubi/eba.c`
Implements the Eraseblock Association layer: the in-memory LEB->PEB mapping table, per-LEB lock tree, logical read/write/unmap semantics, atomic LEB replacement, and interaction with wear leveling and fastmap during mapping changes.

Important symbols/config:
- Mapping structures: `struct ubi_eba_entry`, `struct ubi_eba_table`.
- Lock-tree machinery: `ltree_lookup`, `ltree_add_entry`, `leb_read_lock/unlock`, `leb_write_lock/trylock/unlock`.
- Mapping APIs: `ubi_eba_is_mapped`, `ubi_eba_get_ldesc`, `ubi_eba_create_table`, `ubi_eba_replace_table`.
- I/O entry points: `ubi_eba_read_leb`, `ubi_eba_read_leb_sg`, `ubi_eba_write_leb`, `ubi_eba_write_leb_st`, `ubi_eba_atomic_leb_change`, `ubi_eba_unmap_leb`.
- Recovery/move helpers: `check_mapping` (fastmap fixup), `recover_peb`, `try_write_vid_and_data`, `ubi_eba_copy_leb`, `ubi_eba_init`.

Dependencies/integration:
- Consumes MTD I/O helpers, CRC32, WL allocation/return/scrub APIs, fastmap semaphores (`fm_eba_sem`), and volume metadata from attach-time structures.
- `cdev.c` volume read/write/ioctl paths land here for actual LEB operations.
- `fastmap.c` serializes mapping snapshots via `ubi_eba_get_ldesc()` and validates mappings with `checkmap`.

Risks:
- Concurrency is central: per-LEB rwsems, `ltree_lock`, `buf_mutex`, `volumes_lock`, `alc_mutex`, and `fm_eba_sem` must compose correctly.
- Fastmap attach can leave stale mappings; `check_mapping()` repairs them lazily on first read/write.
- Many write failures trigger recovery by remapping to a fresh PEB; fatal paths flip the whole device to read-only mode.
- Static-volume reads may escalate to CRC checking after ECC symptoms; dynamic volumes do not enforce the same data-CRC contract.

Study notes:
- The best mental model is “EBA owns logical addressability, WL owns physical block supply.”
- `ubi_eba_copy_leb()` is particularly important for wear leveling: it must avoid races with volume deletion and cannot block on LEB locks indefinitely.
