## `sources/bpf-next/drivers/mailbox/tegra-hsp.c`
- Tegra HSP mailbox controller driver for two transport types: doorbells (`mbox_db`) and shared mailboxes (`mbox_sm`). `tegra_hsp_probe()` reads `HSP_INT_DIMENSIONING`, builds channel tables, registers two mailbox controllers, and wires optional doorbell/shared IRQs from DT.
- Key symbols: `struct tegra_hsp_soc` encodes SoC register layout/features; `tegra_hsp_doorbell_*` handles one-bit triggers; `tegra_hsp_sm_*` implements 32-bit and 128-bit shared mailbox payloads; `*_xlate()` translates DT phandles using `dt-bindings/mailbox/tegra186-hsp.h`.
- Risks/study notes: `tegra_hsp_mailbox_flush()` only polls `HSP_SM_SHRD_MBOX`, so 128-bit mailbox flushing may not match the tag-based path; receive helpers pass temporary payload pointers directly into `mbox_chan_received_data()`, so client lifetime assumptions matter; resume replays startup state rather than rebuilding hardware from first principles.

## `sources/bpf-next/drivers/mailbox/ti-msgmgr.c`
- TI Message Manager / Secure Proxy mailbox controller. It models SoC integration with `struct ti_msgmgr_desc`, allocates one `ti_queue_inst` per valid queue/thread, exposes them through the mailbox framework, and supports both interrupt-driven RX and suspend-time polled RX.
- Key symbols: `ti_msgmgr_queue_rx_data()` does strict 32-bit MMIO reads of full message slots; `ti_msgmgr_send_data()` writes payload, zero-fills remaining registers for compatibility, and optionally polls a response queue; `ti_msgmgr_of_xlate()` uses either `(queue_id, proxy_id)` or just `proxy_id` for secure proxy instances.
- Risks/study notes: `ti_msgmgr_send_data()` returns `false` on queue error, which is effectively success in an `int` API; `ti_msgmgr_queue_setup()` checks `queue_id > d->queue_count`, so an equal-to-count queue ID would slip through; PM suspend/resume flips RX queues into polled mode because TI-SCI traffic may continue during late/noirq phases.

## `sources/bpf-next/drivers/mailbox/zynqmp-ipi-mailbox.c`
- Xilinx/ZynqMP IPI mailbox driver. One platform device owns multiple child mailbox devices, each with fixed TX/RX channels backed by firmware-managed IPI mailboxes accessed through SMC/HVC calls.
- Key symbols: `zynqmp_ipi_fw_call()` abstracts SMC vs HVC; `zynqmp_ipi_mbox_probe()` registers a child `struct device` and mailbox controller; `zynqmp_ipi_setup()` maps explicit request/response buffers, while `versal_ipi_setup()` derives buffer windows from encoded message-buffer addresses to support mixed buffered/bufferless IPIs.
- Risks/study notes: IRQ handling scans all mailboxes on every interrupt and re-queries firmware state, so fanout cost scales with child count; SGI mode is more complex, using per-CPU IRQs plus CPU hotplug callbacks; buffer setup is DT/firmware-contract heavy, especially the Versal address-bit derivation using `SRC_BITMASK`, `DEST_OFFSET`, and `RESP_OFFSET`.

## `sources/bpf-next/drivers/mcb/Kconfig`
- Build-time entry point for MEN Chameleon Bus support. `MCB` gates the subsystem, with optional carrier drivers `MCB_PCI` and `MCB_LPC`.
- Important configuration: `MCB` depends on `HAS_IOMEM`; `MCB_PCI` adds a PCI-based carrier; `MCB_LPC` adds a non-PCI/LPC carrier. Module names are documented as `mcb.ko`, `mcb-pci.ko`, and `mcb-lpc.ko`.
- Study notes: this file is purely capability/config wiring; actual device discovery and bus behavior live in `mcb-core.c`, `mcb-parse.c`, and the carrier drivers.

## `sources/bpf-next/drivers/mcb/Makefile`
- Defines the MCB object graph: core bus logic is built into `mcb.o`, with carrier frontends as separate modules/objects.
- Important build wiring: `mcb-y += mcb-core.o mcb-parse.o`; `obj-$(CONFIG_MCB_PCI)` and `obj-$(CONFIG_MCB_LPC)` add the carrier drivers independently.
- Study notes: parsing logic is shared by both carriers, which is why `mcb-parse.o` is linked into the core archive rather than the individual carrier objects.

## `sources/bpf-next/drivers/mcb/mcb-core.c`
- Core MCB bus implementation. It registers `bus_type mcb`, matches `mcb_driver` tables against `mcb_device.id`, manages carrier bus objects and child device objects, and exports the public registration/resource API.
- Key symbols: `__mcb_register_driver()`, `mcb_alloc_bus()`, `mcb_device_register()`, `mcb_release_bus()`, `mcb_get_resource()`, `mcb_request_mem()`, and `mcb_get_irq()`. Carrier sysfs attributes expose parsed FPGA header metadata (`revision`, `model`, `minor`, `name`).
- Risks/study notes: `mcb_devices_unregister()` and `mcb_bus_add_devices()` iterate `bus->dev.bus` globally via `bus_for_each_dev()` and do not filter to a specific carrier bus instance, so the visible code suggests cross-bus attach/unregister side effects; probe/remove intentionally pin the parent carrier driver module while a child driver is bound.

## `sources/bpf-next/drivers/mcb/mcb-internal.h`
- Internal Chameleon format definitions shared by parser and carrier drivers. It defines vendor/device IDs, table magic/constants, descriptor types, bus types, and the raw descriptor/header layouts.
- Key symbols: `struct chameleon_fpga_header`, `struct chameleon_gdd`, `struct chameleon_bdd`, `struct chameleon_bar`, plus extraction macros like `GDD_IRQ()`, `GDD_DEV()`, `GDD_BAR()`, and `BAR_CNT()`.
- Risks/study notes: `struct chameleon_bdd` uses packed C bitfields, which are layout-sensitive and usually avoided for stable binary formats; in this subset bridge descriptors are declared but not meaningfully consumed, so `chameleon_bdd` is mostly a format placeholder.

## `sources/bpf-next/drivers/mcb/mcb-lpc.c`
- LPC/non-PCI carrier for MCB devices. It creates a synthetic platform device based on DMI matches, maps a fixed FPGA window, parses the Chameleon table, and then publishes discovered child devices on the MCB bus.
- Key symbols: `mcb_lpc_create_platform_device()` seeds resources from DMI `driver_data`; `mcb_lpc_probe()` requests/maps memory, calls `chameleon_parse_cells()`, and then calls `mcb_bus_add_devices()`. Supported boards are hard-coded as `SC24` and `SC31`.
- Risks/study notes: the driver remaps only when the parsed table is smaller than `CHAM_HEADER_SIZE`; if the real table were larger than the initial header-sized map, the current flow would already have parsed beyond the mapped window; platform-device creation is global (`mcb_lpc_pdev`), so multi-instance scaling is not a goal here.

## `sources/bpf-next/drivers/mcb/mcb-parse.c`
- Shared Chameleon table parser. It reads the FPGA header, optional BAR descriptor block, then iterates descriptor cells and instantiates `mcb_device` objects for general device descriptors.
- Key symbols: `chameleon_parse_cells()` is the entry point; `chameleon_get_bar()` chooses explicit BARs vs implicit `mapbase`; `chameleon_parse_gdd()` converts raw descriptor fields into `mcb_device` IDs/resources and calls `mcb_device_register()`.
- Risks/study notes: `chameleon_parse_bdd()` is a stub returning 0, so bridge descriptors are effectively ignored; the parser trusts the caller’s mapping while walking variable-length tables, which is why the caller-side “header first, maybe remap later” pattern is important to scrutinize; BAR descriptors reject counts outside `1..CHAMELEON_BAR_MAX`.

## `sources/bpf-next/drivers/mcb/mcb-pci.c`
- PCI carrier for MCB. It enables the PCI device, maps BAR0, parses the Chameleon table, overrides per-child IRQ resolution to the PCI IRQ line, and then publishes MCB child devices.
- Key symbols: `mcb_pci_probe()` is the main bring-up path; `mcb_pci_get_irq()` supplies carrier IRQs to child drivers through `mcb_bus->get_irq`; PCI IDs cover MEN and Altera vendor IDs with the same Chameleon device ID.
- Risks/study notes: I/O-mapped PCI BARs are explicitly unsupported; like the LPC driver, it initially maps only `CHAM_HEADER_SIZE` and only remaps when the detected table is smaller, so oversized tables would be a concern; child IRQ granularity is flattened to the parent PCI IRQ.

## `sources/bpf-next/drivers/md/Kconfig`
- Top-level configuration for Linux MD RAID and device-mapper. `MD` enables the menu, `BLK_DEV_MD` enables software RAID core, and `BLK_DEV_DM` enables the device-mapper core with a large menu of targets.
- Important configuration: many targets pull in algorithmic or subsystem dependencies via `select` (`RAID6_PQ`, async XOR/PQ, crypto hashes/ciphers, persistent-data, bio prison, audit, zoned block support). Several options are builtin-only or boot-path relevant, such as `MD_AUTODETECT` and `DM_INIT`.
- Risks/study notes: this file mixes mature, experimental, and deprecated features in one matrix (`MD_LLBITMAP`, `MD_BITMAP_FILE`, `DM_CACHE`, `DM_ERA`, `DM_CLONE`, `DM_SWITCH`, `DM_EBS`); `DM_RAID` depends on and selects MD personalities, so build/link behavior crosses the MD and DM halves of the directory.

## `sources/bpf-next/drivers/md/Makefile`
- Build graph for MD RAID, device-mapper, and subdirectories such as `bcache/`, `persistent-data/`, `dm-vdo/`, and `dm-pcache/`.
- Important build wiring: object aggregates like `dm-mod-y`, `md-mod-y`, `raid456-y`, and `dm-cache-y` define composition; config-gated `obj-*` lines expose each RAID personality or DM target as builtin/module objects.
- Study notes: the comment about link order is substantive, not decorative: RAID personalities must initialize before `md.o` for autodetection/autoload paths; several features append extra objects only for builtin `y` configs (`md-autodetect.o`, `dm-init.o`, `dm-uevent.o`, `dm-zone.o`, `dm-ima.o`, `dm-audit.o`).

## `sources/bpf-next/drivers/md/bcache/Kconfig`
- Configuration for the bcache subsystem. `BCACHE` enables the core cache/backing-device implementation, with optional debugging and async registration support.
- Important configuration: selecting `BCACHE` pulls in `CRC64` and `CLOSURES`; `BCACHE_DEBUG` enables expensive checks/tools; `BCACHE_ASYNC_REGISTRATION` adds `/sys/fs/bcache/register_async` for deferred device registration.
- Study notes: this file exposes only coarse feature toggles; most behavioral policy is runtime/sysfs-driven and implemented in the larger bcache codebase.

## `sources/bpf-next/drivers/md/bcache/Makefile`
- Defines the bcache compilation unit list and order for the `bcache.o` aggregate.
- Important build wiring: core subsystems here include allocation (`alloc.o`), btree/key management (`bset.o`, `btree.o`), metadata/journal (`journal.o`, `super.o`), I/O (`io.o`, `request.o`, `writeback.o`), and sysfs/trace/debug modules.
- Study notes: the split reflects the architectural comments in `bcache.h`: bucket allocator, btree/index, journal, writeback, and moving GC are distinct subsystems.

## `sources/bpf-next/drivers/md/bcache/alloc.c`
- Bucket allocator and open-bucket data placement engine for bcache. It manages bucket generations/priorities, invalidation, freelists, allocator thread behavior, and per-write-stream sector allocation within open buckets.
- Key symbols: `bch_inc_gen()`, `bch_rescale_priorities()`, `bch_can_invalidate_bucket()`, `invalidate_buckets_{lru,fifo,random}()`, `bch_allocator_thread()`, `bch_bucket_alloc()`, `bch_bucket_alloc_set()`, and `bch_alloc_sectors()`. `pick_data_bucket()` tries to segregate flash-only vs cached-device traffic and preserve locality via `write_point`.
- Risks/study notes: correctness depends heavily on `bucket_lock`, pin counts, and ordering with `bch_prio_write()`; `invalidate_needs_gc` is a backpressure signal that can stall allocation until GC advances; the allocator thread intentionally keeps waiting after IO disable via `wait_for_kthread_stop()`, so shutdown sequencing matters.

## `sources/bpf-next/drivers/md/bcache/bcache.h`
- Main internal bcache header. It contains a long architecture overview plus the in-memory definitions for buckets, cache devices, cached devices, cache sets, allocator reserves, flags, and many inline helpers used across the subsystem.
- Key symbols: `struct bucket`, `struct bcache_device`, `struct cached_dev`, `struct cache`, `struct cache_set`; GC/priority bitfield macros (`GC_MARK`, `GC_SECTORS_USED`, `GC_MOVE`); state flags like `CACHE_SET_*`; pointer/bucket helpers such as `PTR_BUCKET()`, `bucket_gc_gen()`, and `closure_bio_submit()`.
- Risks/study notes: this file encodes many locking and lifetime contracts implicitly in comments and inline helpers rather than types; the subsystem relies on bitfield-like packing inside `struct bucket` plus atomic access conventions; the top-of-file commentary is high-value reading because later source assumes that mental model.

## `sources/bpf-next/drivers/md/bcache/bcache_ondisk.h`
- On-disk format definition for bcache metadata: keys, pointers, superblocks, journal entries, priority sets, UUID records, and btree node sets.
- Key symbols: field encoders/decoders (`KEY_FIELD`, `PTR_FIELD`, `MAKE_PTR`, `KEY_*`, `PTR_*`), superblock versions (`BCACHE_SB_VERSION_*`), cache/backing-device flags (`CACHE_SYNC`, `BDEV_CACHE_MODE`, `BDEV_STATE`), and metadata records `struct cache_sb_disk`, `struct jset`, `struct prio_set`, `struct bset`.
- Risks/study notes: this is ABI-critical packed layout code, and `struct cache_sb` is explicitly not layout-identical to `struct cache_sb_disk`, so conversion code must stay deliberate; many other files assume “checksum is first 8 bytes” for metadata records; version constants show both historical compatibility and feature-gated newer formats.

## `sources/bpf-next/drivers/md/bcache/bset.c`
- Implementation of bcache key/bset mechanics: debug validation, keylist memory management, extent trimming, compressed auxiliary search tree construction, insertion/merge rules, btree iteration, and bset sorting/mergesort.
- Key symbols: `bch_bset_build_written_tree()` and `make_bfloat()` build the compressed lookup tree; `bch_btree_insert_key()` handles merge/overwrite insertion logic; `__bch_bset_search()` chooses between linear, lookup-table, and compressed-tree search; `btree_mergesort()` and `bch_btree_sort_*()` compact/sort nodes.
- Risks/study notes: this is one of the densest correctness/performance areas in bcache, with delicate pointer arithmetic around variable-length keys and cacheline-indexed search trees; failed compressed-key cases fall back via `exponent == 127`; debug builds can panic on ordering/overlap invariants, which signals how central these assumptions are.

## `sources/bpf-next/drivers/md/bcache/bset.h`
- Internal API and design notes for bkeys/bsets/btree-key handling. It defines `struct bset_tree`, `struct btree_keys`, iterator/keylist types, search/sort interfaces, and a large set of inline helpers around key comparison, key slicing, and iteration.
- Key symbols: `struct btree_keys_ops` is the polymorphic hook set used by higher btree logic; iterator helpers (`bch_btree_iter_stack_init()`, `bch_btree_iter_next()`), key mutation helpers (`bch_cut_front()`, `bch_cut_back()`, `preceding_key()`), and stats/sort declarations shape most of the `bset.c` behavior.
- Risks/study notes: the “invalid” vs “bad” pointer distinction is subtle but intentional and affects GC/rewrite behavior; many helpers encode extent ordering assumptions with `BUG_ON`; the comments explain the compressed auxiliary search-tree design and are effectively part of the implementation contract.
