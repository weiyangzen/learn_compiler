## `sources/libabigail/tests/data/test-diff-suppr/test45-abi.xml`

**Purpose:** Partial libabigail ABI XML fixture. This chunk records exported ELF symbols, C type declarations, struct layouts, enum values, typedefs, pointer/function types, and per-translation-unit `<abi-instr>` sections for Linux kernel block-layer and utility code. It is test data, not executable source.

**Important symbols/configuration:** The visible ABI surface is dominated by block subsystem exports: elevator APIs, request queue lifecycle, request mapping/execution/merge/timeout helpers, block device ioctls, gendisk/partition APIs, blk-mq queue/tag/debugfs/PCI/virtio helpers, cgroup block policy hooks, badblocks, SCSI ioctl, runtime PM, and queue settings. It also includes library exports from `lib/lockref.c`, `lib/bcd.c`, `lib/parser.c`, `lib/debug_locks.c`, `lib/random32.c`, `lib/kasprintf.c`, and the start of `lib/bitmap.c`.

**Types and ABI details:** The XML encodes stable ABI-relevant layout data such as struct sizes and member bit offsets for `blk_mq_tag_set`, `blk_mq_queue_map`, `rq_map_data`, `badblocks`, `disk_part_iter`, `scsi_request`, `blkcg_policy`, `pci_dev`, `pci_bus`, `virtio_device`, `virtqueue`, `vring*`, `match_token`, `substring_t`, and `rnd_state`. It also records enums such as `rq_qos_id`, `blk_eh_timer_return`, `pr_type`, `pci_channel_state`, and typedef-driven callback signatures used by blk-mq, block cgroups, PCI, virtio, and parser code.

**Dependencies:** Type references are internal `type-id-*` links across the XML, so declarations in this chunk depend on earlier and later parts of the same file. Many visible declarations reference kernel headers under `include/linux`, `include/uapi/linux`, `include/scsi`, and `include/trace/events`. The chunk begins and ends mid-structure/mid-function-list, so it is not independently well-formed XML.

**Integration role:** In libabigail tests, this fixture likely serves as an ABI corpus for diff/suppression behavior. The important behavior is exact preservation of symbol names, type IDs, source locations, sizes, offsets, parameter/return type references, and ELF symbol IDs so `abidiff`-style comparisons can reproduce expected ABI changes.

**Risks:** Hand-editing this data is fragile: changing a `type-id`, layout offset, size, enum value, callback signature, or exported function declaration can invalidate many cross-references or alter test outcomes. The apparent unusual small bit offsets in some structs likely represent bitfields or ABI extractor output and should not be normalized without checking the full XML.

**Study notes:** Read this as ABI metadata, not implementation logic. The fastest way to understand a symbol is to follow its `<function-decl>` parameter `type-id`s to nearby `<pointer-type-def>`, `<typedef-decl>`, `<class-decl>`, or `<function-type>` entries. For tests, focus on exported symbol identity, struct layout, and callback prototype stability rather than source behavior.
