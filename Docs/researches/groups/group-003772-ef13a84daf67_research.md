## `sources/bpf-next/include/linux/mailbox/mtk-vcp-mailbox.h`
Defines a tiny MediaTek VCP mailbox ABI shared between IPC code and the mailbox driver. `MTK_VCP_MBOX_SLOT_MAX_SIZE` fixes the maximum slot size at `0x100`, and `struct mtk_ipi_info` carries the shared buffer pointer plus metadata (`len`, logical `id`, mailbox `index`, `slot_ofs`, RX `irq_status`).
Depends only on basic kernel integer types via includers; this header is an interface contract, not an implementation. Main risk is ABI drift or misuse of `msg`/`len`/`slot_ofs` by producers and consumers, because no validation helpers are provided here.

## `sources/bpf-next/include/linux/mailbox/riscv-rpmi-message.h`
Declares the RISC-V RPMI wire/message model and Linux mailbox wrapper used to send RPMI requests over `mbox_chan`. Key pieces are version packing macros, packed protocol structs (`rpmi_message_header`, `rpmi_message`, `rpmi_notification_event`), RPMI service-group/service IDs, `enum rpmi_mbox_message_type`, and `struct rpmi_mbox_message` with unions for attribute, request/response, and notification payloads.
Dependencies are explicit: `errno.h`, `mailbox_client.h`, `types.h`, `wordpart.h`; integration point is `rpmi_mbox_send_message()`, which calls `mbox_send_message()` and then forces completion via `mbox_client_txdone()`. Study the error bridge `rpmi_to_linux_error()` and the init helpers first; biggest risks are endianness/packed-layout assumptions, caller-managed buffer lifetimes, and the subtle semantic split between protocol `service_id` and Linux mailbox `type`.

## `sources/bpf-next/include/linux/mailbox/zynqmp-ipi-message.h`
Provides the ZynqMP mailbox payload shape for IPI traffic: `struct zynqmp_ipi_message` is a length plus flexible-array payload. The comment states the effective maximum data size is fixed at 32 bytes, but that limit is only documented here, not encoded in the type.
Integration is through generic `mbox_send_message()` callers that pass this struct to a ZynqMP mailbox controller. Risk is obvious: callers must self-enforce the 32-byte limit and ensure the backing allocation matches `len`.

## `sources/bpf-next/include/linux/mailbox_client.h`
Defines the public mailbox client-side contract: `struct mbox_client` and the exported APIs for binding, requesting channels, sending, flushing, peeking, txdone signaling, and freeing channels. Important behavioral knobs are `tx_block`, `tx_tout`, `knows_txdone`, plus the three atomic callbacks `rx_callback`, `tx_prepare`, and `tx_done`.
This header depends on the device model and OF support, and it integrates with controller-side abstractions from `mailbox_controller.h`. Study notes: the API surface is intentionally small, but concurrency semantics matter a lot because several callbacks are documented as atomic and controller/client must agree on who drives transmit completion.

## `sources/bpf-next/include/linux/mailbox_controller.h`
Defines the mailbox controller/provider side: `MBOX_NO_MSG`, txdone mode bits, `struct mbox_chan_ops`, `struct mbox_controller`, queue length constant `MBOX_TX_QUEUE_LEN`, and the runtime channel object `struct mbox_chan`. It establishes the split between controller hardware methods (`send_data`, `flush`, `startup`, `shutdown`, `last_tx_done`, `peek_data`) and framework-owned state such as queued messages, `active_req`, completion, and polling timer fields.
Dependencies include timers, completion, OF, spinlocks, and generic device types. Integration role is central: all mailbox drivers register a controller here, and all mailbox clients ultimately operate against `struct mbox_chan`; risks are mostly around atomic-context requirements, IRQ-vs-poll txdone selection, and respecting the framework queueing model rather than managing parallel state out of band.

## `sources/bpf-next/include/linux/maple.h`
Declares the SH/Dreamcast Maple bus core data structures and command/response enums. Important symbols are the bus protocol enums (`maple_code`, `maple_file_errors`), transport objects (`maple_buffer`, `mapleq`), device descriptors (`maple_devinfo`, `maple_device`, `maple_driver`), and helper registration/packet APIs like `maple_driver_register()` and `maple_add_packet()`.
It depends on architecture-specific `<mach/maple.h>` plus the generic driver model. Integration role is a classic subsystem header for Maple controller/client drivers; risk areas are packed protocol assumptions, callback-driven async behavior, and the use of embedded `struct device` objects with custom busy/wait semantics.

## `sources/bpf-next/include/linux/maple_tree.h`
This is the public/core interface for Maple Tree, Linux’s RCU-aware adaptive range tree. It exposes dense internal layout constants, node/metadata structs (`maple_range_64`, `maple_arange_64`, `maple_node`, `maple_tree`, `ma_state`, `ma_wr_state`), initialization macros (`MTREE_INIT`, `MA_STATE`), and the full normal plus advanced API (`mtree_*`, `mas_*`, iterators, debugging helpers).
Dependencies are substantial: kernel core types, RCU, spinlocks, debug config, and external Rust bindings are explicitly called out in the `MA_STATE` comment. Integration role is broad across MM and other range-index users; study notes are to start with the public `mtree_*` API, then `ma_state`, then node encoding comments; major risks are pointer bit-stealing, lock/RCU mode interactions, CONFIG-sensitive layout changes, and the fact that several fields/macros are effectively ABI to non-C consumers.

## `sources/bpf-next/include/linux/marvell_phy.h`
Collects Marvell PHY ID constants, a comparison mask, a family-ID helper, and a few `phy_device->dev_flags` bit definitions. It is a pure identification/configuration header used by PHY drivers and board code.
Dependency surface is minimal, but it integrates with the MDIO/PHY subsystem as a shared constant table. Main study point is that several IDs represent entire switch families or vendor-modified variants, so matching logic must respect `MARVELL_PHY_ID_MASK` and not assume one-ID-per-chip.

## `sources/bpf-next/include/linux/math.h`
Provides generic integer math helpers/macros: alignment/rounding (`round_up`, `round_down`, `roundup`, `rounddown`), division helpers, fraction structs, `mult_frac`, `abs`, `abs_diff`, `reciprocal_scale`, and prototypes for `int_pow()` / `int_sqrt()`. Many macros use GNU C extensions to preserve types and avoid double evaluation.
Dependencies include `asm/div64.h` and UAPI kernel helpers. Integration role is ubiquitous utility code; risks are mostly semantic: power-of-two preconditions are not runtime checked, `abs()` is undefined for signed minimums, and several helpers rely on statement expressions / `typeof`, so portability is intentionally Linux-specific.

## `sources/bpf-next/include/linux/math64.h`
Extends `math.h` with 64-bit division/multiply helpers that vary by `BITS_PER_LONG` and optional `__int128` support. Important symbols are `div_u64_rem`, `div64_u64[_rem]`, `mul_u64_u32_shr`, `mul_u64_u64_shr`, `mul_u64_u32_div`, `mul_u64_add_u64_div_u64()`, and roundup/closest macros for 64-bit division.
Dependencies are architecture-sensitive: `asm/div64.h`, `vdso/math64.h`, and config/compiler support for 128-bit math. Integration role is low-level arithmetic plumbing for timekeeping, networking, MM, etc.; key study risk is that behavior and implementation strategy differ sharply between 32-bit and 64-bit builds, especially for overflow, divide-by-zero, and shift edge cases.

## `sources/bpf-next/include/linux/mbcache.h`
Declares the metadata block cache interface used by filesystems: `struct mb_cache`, `struct mb_cache_entry`, lifecycle APIs, lookup/iteration helpers, and `mb_cache_entry_put()` inline refcount logic. The entry struct combines global list linkage, hashed linkage under bitlocks, a refcount, immutable key/value, and reusable/reference flags.
Dependencies are hash/list/atomic/fs primitives. Integration role is shared FS infrastructure, likely for extended-attribute or metadata block dedup caches; main risks are concurrency correctness around hashed lifetime (`e_refcnt > 0` guarantee), wakeup timing in the inline `put`, and the split between reusable vs. deletable entries.

## `sources/bpf-next/include/linux/mbus.h`
Defines Marvell MBUS DRAM-window metadata and the public API for querying or programming MBUS decode windows. The main data shape is `struct mbus_dram_target_info` with up to four chip-select windows, plus helpers and configuration constants like `MVEBU_MBUS_PCI_IO`, `MVEBU_MBUS_NO_REMAP`, and `MVEBU_MBUS_MAX_WINNAME_SZ`.
Behavior is heavily gated by `CONFIG_PLAT_ORION` and `CONFIG_MVEBU_MBUS`, with stub fallbacks returning `NULL` or `-EINVAL` elsewhere. Integration role is SoC/platform support; risk is compile-time feature dependence and architecture-specific stubs that silently change available functionality.

## `sources/bpf-next/include/linux/mc146818rtc.h`
Defines the classic MC146818 RTC/CMOS register map, bitfields, and the board/platform extension struct `cmos_rtc_board_info`. Important symbols are the register indices (`RTC_SECONDS`...`RTC_REG_D`), control/status bits (`RTC_UIP`, `RTC_SET`, `RTC_PIE`, `RTC_IRQF`, `RTC_VRT`), exported `rtc_lock`, and helper APIs such as `mc146818_get_time()` / `mc146818_set_time()`.
Dependencies span asm I/O, RTC core APIs, BCD helpers, delay, PM trace, and architecture-specific access macros. Integration role is the generic RTC/CMOS ABI; biggest risks are hardware timing/UIP races, platform-specific address-space quirks, and the fact that alarm/day/month/century support is optional and surfaced through board data.

## `sources/bpf-next/include/linux/mc33xs2410.h`
Tiny SPI-side helper header for the NXP/Liebherr `mc33xs2410` PWM-related device namespace. It imports the module namespace `PWM_MC33XS2410` and declares three register access helpers: two reads (`read_reg_ctrl`, `read_reg_diag`) and one masked write (`modify_reg`).
Dependency is just SPI. Integration role is cross-driver symbol sharing for consumers that need common register access; risk is low here, but the interface is intentionally narrow and assumes callers know the register map and distinction between control vs. diagnostic spaces.

## `sources/bpf-next/include/linux/mc6821.h`
Describes the memory-mapped Motorola MC6821 PIA layout using `struct pia`, unions for overlapping data-direction vs. data registers, and pad arrays controlled by `PIA_REG_PADWIDTH`. Important symbols are convenience aliases (`ppra`, `pddra`, `pprb`, `pddrb`) and control-bit macros such as `PIA_C1_ENABLE_IRQ`, `PIA_DDR`, `PIA_IRQ1`, `PIA_IRQ2`.
This is hardware-layout-only and expects the includer to provide register spacing via `PIA_REG_PADWIDTH`. Risk is almost entirely ABI/layout related: wrong padding or wrong interpretation of the control-register mode bit will point code at the wrong overlaid register.

## `sources/bpf-next/include/linux/mcb.h`
Defines the MEN Chameleon Bus core object model: `struct mcb_bus`, `mcb_device`, `mcb_driver`, conversion helpers, and registration/allocation/resource APIs. Key symbols include `CHAMELEON_FILENAME_LEN`, embedded `struct device` usage, bus/device IDs from `mod_devicetable`, and driver-registration macros like `module_mcb_driver`.
Dependencies are standard driver-core and IRQ/resource types. Integration role is a full subsystem header for FPGA-described devices on Chameleon carriers; risks are mainly lifetime/ownership issues around allocated bus/device objects and keeping BAR/IRQ resource bookkeeping consistent.

## `sources/bpf-next/include/linux/mdev.h`
Declares the mediated device core API used for virtual devices backed by a parent device. Important pieces are `struct mdev_device`, `struct mdev_type`, `struct mdev_parent`, `struct mdev_driver`, plus registration helpers for parents and drivers.
Dependencies include the device core and UUIDs. Integration role is VFIO/mdev-style virtualization infrastructure; study notes: understand the split between parent registration and per-type sysfs exposure, and watch the synchronization story around `unreg_sem`, `available_instances`, and `active` device lifetime.

## `sources/bpf-next/include/linux/mdio-bitbang.h`
Provides the abstraction for software-bitbanged MDIO buses. `struct mdiobb_ops` defines four line-control callbacks, `struct mdiobb_ctrl` stores ops and optional Clause 22 opcode overrides, and the API exposes C22/C45 read/write helpers plus allocation/free of an unregistered `mii_bus`.
Dependency is the PHY subsystem. Integration role is adapter glue for GPIO-like MDIO implementations; biggest risks are timing/electrical correctness living outside this header and controller-specific opcode overrides that can subtly break standard transactions.

## `sources/bpf-next/include/linux/mdio-mux.h`
Declares the MDIO bus multiplexer framework. The core API is `mdio_mux_init()` with a `switch_fn(cur, desired, data)` callback and opaque `mux_handle`, plus `mdio_mux_uninit()`.
Dependencies are `device.h` and `phy.h`. Integration role is simple but important: it lets a parent MDIO bus expose child buses behind a selector; risk is mostly in caller-provided switching logic and ensuring the correct parent bus/device-tree relationship.

## `sources/bpf-next/include/linux/mdio.h`
This is the main generic MDIO core header for non-PHY and PHY-adjacent devices. It defines `struct mdio_device`, `mdio_driver_common`, `mdio_driver`, `mdio_if_info`, registration helpers, raw and locked bus accessors (`mdiobus_*`, `__mdiobus_*`, C45 variants), device convenience wrappers, and a large set of inline translation helpers between MDIO register bits and ethtool/linkmode representations.
Dependencies are broad: UAPI MDIO constants, bitfields, module tables, GPIO/reset control, netdevice/ethtool types, and PHY bus infrastructure. Integration role is foundational across Ethernet; study notes: separate the bus/device model from the ethtool conversion helpers, then the accessor layers; major risks are lock nesting (`MDIO_MUTEX_*`), Clause 22 vs Clause 45 addressing confusion, and using helper conversions that only cover certain subsets of standard bits.

## `sources/bpf-next/include/linux/mdio/mdio-i2c.h`
Defines the MDIO-over-I2C bridge interface. The only substantial symbols are `enum mdio_i2c_proto` and `mdio_i2c_alloc()` for creating an `mii_bus` backed by an `i2c_adapter`.
It integrates adapter-specific management protocols such as `MDIO_I2C_MARVELL_C22`, `MDIO_I2C_C45`, and `MDIO_I2C_ROLLBALL`. Risk is protocol mismatch: callers must choose the right bridge flavor because the header provides no runtime negotiation.

## `sources/bpf-next/include/linux/mdio/mdio-mscc-miim.h`
Small helper API for Microsemi/Vitesse switch MDIO interfaces exposed through regmap. `mscc_miim_setup()` wires a `struct device`, output `mii_bus`, bus name, register map, status offset, and an `ignore_read_errors` policy bit.
Dependencies are device, PHY, and regmap layers. Integration role is a convenience constructor for a specific MDIO-host implementation; risk is mainly parameter correctness, especially status offset and whether read errors should be masked.

## `sources/bpf-next/include/linux/mdio/mdio-regmap.h`
Declares a generic way to register MMIO/regmap-backed MDIO buses. `struct mdio_regmap_config` captures parent device, `regmap`, bus `name`, allowed address mask, and optional autoscan, and `devm_mdio_regmap_register()` publishes the bus.
Dependency is the PHY bus layer plus regmap. Integration role is generic infrastructure for internal PHY/PCS blocks reachable via register windows; key risk is misdescribing `valid_addr`/`autoscan`, which affects enumeration and address validity.

## `sources/bpf-next/include/linux/mdio/mdio-xgene.h`
Provides register definitions, bitfield helpers, private state, and function prototypes for the Applied Micro X-Gene MDIO driver. Important symbols include many CSR offsets, field-position macros, `SET_VAL`/`GET_VAL` wrappers, `struct xgene_mdio_pdata`, and read/write helpers for MAC and RGMII MDIO access.
Dependencies are low-level MMIO, spinlocks, clocks (indirectly through `struct clk *`), and the PHY subsystem. Integration role is clearly driver-internal support; risks are register-definition duplication/maintenance, bitfield correctness, and synchronization around `mac_lock` for mixed MAC/MDIO CSR access.

## `sources/bpf-next/include/linux/mei_aux.h`
Defines the Intel MEI auxiliary-device wrapper `struct mei_aux_device` around `struct auxiliary_device`. It carries IRQ, BAR, optional extended operational memory resource, and a `slow_firmware` quirk flag.
Dependency is the auxiliary bus. Integration role is to let MEI-backed features appear as auxiliary devices to other drivers; risk is mostly resource-lifetime correctness and honoring the timeout semantics implied by `slow_firmware`.

## `sources/bpf-next/include/linux/mei_cl_bus.h`
Declares the MEI client bus interface exposed to client drivers. Key objects are `struct mei_cl_device`, `struct mei_cl_driver`, registration macros, synchronous/asynchronous send/recv APIs (including `vtag` and timeout variants), callback registration for RX and firmware notifications, enable/disable state helpers, DMA mapping, and the special `mei_cldev_send_gsc_command()` scatter-gather API.
Dependencies include device core, UUIDs, module ID tables, workqueues, and scatterlists. Integration role is the main bus contract between MEI core and client drivers; risks are async callback ordering, enable-state assumptions, timeout handling, and buffer ownership around DMA / SG command paths.

## `sources/bpf-next/include/linux/mem_encrypt.h`
Provides generic memory-encryption address helpers, mostly for AMD SME/SEV-capable systems. Key symbols are `__sme_set`, `__sme_clr`, and the DMA address conversion helpers `dma_addr_encrypted`, `dma_addr_unencrypted`, and `dma_addr_canonical`, with architecture hooks only when `CONFIG_ARCH_HAS_MEM_ENCRYPT` is enabled.
Integration role is cross-arch MM/DMA glue. Main study point is that the helpers collapse to no-ops without config support, so callers must treat them as semantic markers rather than proof that encryption is active.

## `sources/bpf-next/include/linux/memblock.h`
This is the early-boot physical memory allocator and region-tracking API. It defines region/type metadata (`memblock_region`, `memblock_type`, `memblock`), region flags (`MEMBLOCK_*`), alloc/reserve/manipulation APIs, many iteration macros over memory/reserved/free ranges, NUMA helpers, and convenience allocation wrappers such as `memblock_alloc*()` and `memblock_phys_alloc*()`.
Dependencies span MM, init, DMA, NUMA, early boot, and optional memtest/KHO scratch features. Integration role is foundational during boot and hotplug preparation; study it in this order: flags/region structs, iterators, allocation helpers; risks are heavy CONFIG branching, subtle PFN rounding semantics for reserved vs memory regions, and the fact that behavior changes once memblock is discarded on architectures that do not keep it.

## `sources/bpf-next/include/linux/memcontrol.h`
Massive header for cgroup memory accounting, reclaim, LRU integration, object cgroups, socket accounting, writeback, zswap, kmem, and v1/v2 compatibility. Core visible structures are `mem_cgroup`, `mem_cgroup_per_node`, `obj_cgroup`, threshold types, reclaim iterators, plus many inline helpers for folio-to-memcg/objcg lookup, charging/uncharging, lruvec selection, event counting, protection calculations, writeback tracking, socket pressure, and shrinker integration.
Dependencies are correspondingly broad: cgroups, VM stats, writeback, shrinkers, folios, RCU, static keys, and multiple configs (`CONFIG_MEMCG`, `CONFIG_MEMCG_V1`, `CONFIG_CGROUP_WRITEBACK`, `CONFIG_ZSWAP`, `CONFIG_MEM_ALLOC_PROFILING`, etc.). Integration role is central to MM and BPF-visible accounting behavior; main risks are configuration-dependent semantics, lifetime rules around folio/object/memcg binding, and the large number of inline fast paths that assume precise locking or RCU context.

## `sources/bpf-next/include/linux/memfd.h`
Declares the memfd internals exposed to the rest of the kernel: `memfd_fcntl()`, `memfd_alloc_folio()`, mmap seal checking, file allocation, and seal get/add helpers. `MEMFD_ANON_NAME` is the default synthetic name.
Behavior is gated by `CONFIG_MEMFD_CREATE`; otherwise everything degrades to `-EINVAL` or harmless no-op success for mmap seal checking. Integration role is internal VM/VFS support; risk is callers assuming memfd support exists unconditionally or misunderstanding sealing checks as purely metadata rather than access-control enforcement.

## `sources/bpf-next/include/linux/memory-failure.h`
Defines `struct pfn_address_space`, which links a PFN interval tree entry to an `address_space` and a PFN-to-offset translator callback for memory-failure handling. The exported API is just register/unregister, gated by `CONFIG_MEMORY_FAILURE`.
Integration role is to let nonstandard PFN-backed mappings participate in generic machine-check / hwpoison workflows. Main risk is incomplete registration: without correct interval coverage and `pfn_to_vma_pgoff()`, userspace notification/recovery for those PFNs will be wrong or unavailable.

## `sources/bpf-next/include/linux/memory-tiers.h`
Declares the NUMA memory-tier abstraction used for demotion/promotion and abstract performance grouping. Key symbols are tier chunk constants, `MEMTIER_ADISTANCE_DRAM`, `struct memory_dev_type`, and APIs for allocating memory types, computing abstract distance, registering alternative algorithms, default DRAM performance, and demotion-target queries.
Most behavior is under `CONFIG_NUMA`, with extra demotion helpers behind `CONFIG_NUMA_MIGRATION`; otherwise the header collapses to inert stubs. Integration role is MM/NUMA policy support; risk lies in config-dependent no-op behavior and the fact that “distance” is an abstract tiering metric, not raw latency/bandwidth.

## `sources/bpf-next/include/linux/memory.h`
Defines the generic memory-block and memory-group objects exposed through the memory hotplug/sysfs model. Important pieces are `struct memory_group`, `enum memory_block_state`, `struct memory_block`, notifier priorities, and the registration/walk APIs used when `CONFIG_MEMORY_HOTPLUG` is enabled.
Dependencies are node topology, mutexes, and `memory_hotplug.h`. Integration role is the high-level device-model representation of hotpluggable memory; risks are state-machine correctness (`MEM_GOING_*`, cancel states), multi-zone blocks (`zone == NULL`), and keeping group accounting consistent with actual online/offline page transitions.

## `sources/bpf-next/include/linux/memory/ti-aemif.h`
Small TI AEMIF timing API header. It defines `struct aemif_cs_timings` in cycles-minus-one units and exposes `aemif_set_cs_timings()` plus validation via `aemif_check_cs_timings()`.
Integration role is external-memory-interface configuration for drivers/board code using an `aemif_device`. Risk is hardware-facing: units are encoded as “clock cycles - 1”, so off-by-one programming mistakes are easy if callers treat them as raw cycle counts.

## `sources/bpf-next/include/linux/memory_hotplug.h`
Provides the low-level memory hotplug/remove API surface. Important symbols are `enum mmop`, hotplug flags `mhp_t` (`MHP_MERGE_RESOURCE`, `MHP_MEMMAP_ON_MEMORY`, `MHP_NID_IS_MGID`), `struct mhp_params`, zone span locking helpers, add/remove/online/offline functions, node-lock helpers, and pgdat resize primitives.
Dependencies are MM zones, notifiers, spinlocks, sparsemem/vmemmap concepts, and multiple configs (`CONFIG_MEMORY_HOTPLUG`, `CONFIG_MEMORY_HOTREMOVE`, `CONFIG_ARCH_HAS_ADD_PAGES`). Integration role is the control plane under `memory.h`; major risks are architecture/config specialization, required lock ordering for zone resizing, and the semantic difference between adding physical pages, creating linear mappings, and onlining them into a zone.

## `sources/bpf-next/include/linux/mempolicy.h`
Defines NUMA memory policy objects and APIs when `CONFIG_NUMA` is enabled. Core visible structures are `struct mempolicy`, `shared_policy`, `sp_node`, and helpers for refcounting, duplication, equality, VMA/task policy lookup, rebinding, migration, and parsing/stringification.
Dependencies include task/mm/VMA structures, nodemasks, rbtree, and UAPI mempolicy constants. Integration role is per-task/per-VMA NUMA placement policy; risks are largely semantic: shared policies need conditional refs, interleave state depends on address/index tracking, and the header’s stubbed-out non-NUMA mode means many callers must tolerate `NULL`/default-policy behavior.

## `sources/bpf-next/include/linux/mempool.h`
Declares the guaranteed-minimum memory pool abstraction. `mempool_t` tracks preallocated elements, pool callbacks, and waiters; the API covers init/create/resize/destroy, single and bulk alloc/free, and predefined backends for slab, kmalloc, and pages.
Dependencies include scheduler state, allocation tagging hooks, waitqueues, and spinlocks. Integration role is reliability infrastructure for reclaim/IO paths that cannot fail due to transient memory pressure; key risks are choosing an inappropriate `min_nr`, mixing allocation/free backends, and misunderstanding `mempool_alloc()` as nonblocking despite possible wait behavior.

## `sources/bpf-next/include/linux/memregion.h`
Defines a minimal memregion allocation/invalidation interface. `struct memregion_info` records a target node and physical `range`; `memregion_alloc/free` exist only under `CONFIG_MEMREGION`, and CPU cache invalidation APIs exist only when the architecture advertises support.
Integration role is for memory technologies that can replace or erase physical backing without coherent CPU visibility. Main risks are feature absence (stubbed `-ENOMEM` / `-ENXIO`) and the explicit warning that some architectures require cache invalidation but cannot provide it efficiently.

## `sources/bpf-next/include/linux/memremap.h`
Defines the metadata and APIs for `ZONE_DEVICE` / remapped memory. Important structures are `vmem_altmap`, `enum memory_type`, `dev_pagemap_ops`, and `struct dev_pagemap`; helper inlines classify folios/pages as private/coherent/fsdax/p2pdma and expose per-folio `zone_device_data`.
Dependencies span MM zones, ranges, IO resources, percpu refs, and optional `CONFIG_ZONE_DEVICE`, `CONFIG_DEVICE_PRIVATE`, `CONFIG_PCI_P2PDMA`. Integration role is core infrastructure for DAX, HMM/device-private memory, CXL-like coherent memory, and PCI P2P DMA; risks are high because semantics differ radically by `memory_type`, reference management is explicit (`get_dev_pagemap`/`put_dev_pagemap`), and some callbacks are mandatory for private memory migration correctness.

## `sources/bpf-next/include/linux/memstick.h`
Full subsystem header for Sony MemoryStick/MemoryStick Pro. It includes packed wire-register structs, TPC and command enums, host/device/driver/request objects (`memstick_request`, `memstick_dev`, `memstick_host`, `memstick_driver`), capability bits, and host-driver orchestration APIs for request submission, media detection, suspension, and RW register setup.
Dependencies are workqueues, scatterlists, completions, and the device model. Integration role is both protocol ABI and driver framework; main risks are packed-layout and endianness assumptions, async request sequencing via host/card callbacks, and handling multiple bus modes (`SERIAL`, `PAR4`, `PAR8`) and card categories correctly.

## `sources/bpf-next/include/linux/mfd/88pm80x.h`
Large register/ID definition header for Marvell 88PM80x PMIC/MFD devices. It exposes chip IDs, regulator IDs, many register/bit constants for power, GPIO, RTC, GPADC, and PM805 audio/headset blocks, plus the core data structures `pm80x_rtc_pdata`, `pm80x_subchip`, `pm80x_chip`, `pm80x_platform_data`, IRQ wrapper helpers, PM suspend/resume helpers, and init/deinit prototypes.
Dependencies include platform devices, interrupts, regmap, atomics, I2C clients, and regulator init data. Integration role is the shared contract between the MFD core and child drivers; main study points are the paged-register-map organization and `regmap_irq` virtualization, with risks around chip-type variation, IRQ wakeup flag bookkeeping, and platform-data completeness for regulators/RTC/board-specific setup.
