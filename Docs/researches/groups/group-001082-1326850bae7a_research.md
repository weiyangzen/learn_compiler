## `sources/bpf-next/drivers/char/agp/generic.c`
- Purpose: generic AGPGART backend shared by chipset drivers; owns `agp_memory` lifecycle, GATT allocation/programming, aperture sizing helpers, AGP mode negotiation, and generic page allocation/destruction paths.
- Important symbols: global `agp_gatt_table` and `agp_memory_reserved`; memory APIs `agp_allocate_memory()`, `agp_bind_memory()`, `agp_unbind_memory()`, `agp_free_memory()`; GATT APIs `agp_generic_create_gatt_table()`, `agp_generic_insert_memory()`, `agp_generic_remove_memory()`; AGP v2/v3 mode parsers `agp_v2_parse_one()` and `agp_v3_parse_one()`.
- Dependencies: relies heavily on global `agp_bridge`, bridge driver callbacks in `struct agp_bridge_driver`, PCI config access, page/cache attribute helpers (`set_memory_uc`, `set_pages_array_uc`), and arch hooks like `map_page_into_agp()`.
- Integration role: this is the default implementation most chipset drivers plug into via `agp_bridge_driver` tables; chipset-specific files mainly override register programming and TLB flush while reusing these generic alloc/GATT/mode functions.
- Risks: many paths depend on the single global `agp_bridge` instead of the passed `bridge`, which makes multi-bridge behavior fragile; several comments note >4GB encoding is bogus; x86 vs non-x86 cache/mapping paths differ materially; error handling around partially allocated pages depends on driver callback correctness.
- Study notes: track the control flow `probe -> agp_add_bridge -> create_gatt_table/configure -> agp_enable -> alloc/bind/unbind/free`; understand `size_type` switching (`U8/U16/U32/LVL2/FIXED`) because most helpers dispatch on it.

## `sources/bpf-next/drivers/char/agp/intel-agp.c`
- Purpose: Intel host-bridge AGPGART driver for older discrete/host AGP chipsets; programs chipset registers and wires Intel-specific bridge descriptions into the generic AGP core.
- Important symbols: per-chip `*_configure()`, `*_cleanup()`, `*_fetch_size()`, `*_tlbflush()` helpers; `intel_generic_driver` and variant driver tables; chipset lookup table `intel_agp_chipsets[]`; PCI entrypoints `agp_intel_probe()` / `agp_intel_remove()`.
- Dependencies: uses `intel-agp.h` register definitions, generic AGP helpers from `generic.c`, and `intel_gmch_probe()` from `intel-gtt.c` to divert GMCH/integrated-graphics cases away from classic AGP.
- Integration role: for classic Intel AGP bridges it selects a bridge driver by PCI ID and registers it with AGP core; for GMCH-backed devices it defers to the fake-AGP/GTT path.
- Risks: heavy duplication across `*_configure()` functions makes register differences easy to regress; `agp_intel_resume()` blindly calls `bridge->driver->configure()` with no bridge re-discovery; several flows depend on BIOS/resource quirks and PCI BAR repair.
- Study notes: distinguish classic AGP bridge handling here from GMCH/GTT handling in `intel-gtt.c`; the driver tables show exactly which operations are Intel-specific vs generic.

## `sources/bpf-next/drivers/char/agp/intel-agp.h`
- Purpose: register map and PCI ID header shared by Intel AGP and Intel GTT code.
- Important symbols: AGP register offsets like `INTEL_APSIZE`, `INTEL_ATTBASE`, `INTEL_AGPCTRL`; GMCH/GMS stolen-memory bitfields; GTT/PGETBL constants; many Intel host/GPU PCI IDs.
- Dependencies: consumed by both `intel-agp.c` and `intel-gtt.c`; some constants mirror chipset datasheet layout and driver-visible ABI assumptions.
- Integration role: centralizes low-level magic numbers so the two Intel drivers can share chipset detection and register programming.
- Risks: this file mixes classic AGP, GMCH, GTT, and many generation-specific macros; naming overlap (`INTEL_*`, `I8xx_*`, `I915_*`, `I965_*`) requires careful scoping when modifying code.
- Study notes: map IDs into the lookup tables in `intel-agp.c` and `intel-gtt.c`; the stolen-memory masks are especially relevant for `intel_gtt_stolen_size()`.

## `sources/bpf-next/drivers/char/agp/intel-gtt.c`
- Purpose: Intel Graphics Translation Table driver masquerading as AGP for older userspace; also exposes shared GMCH/GTT services used by DRM/i915-style code.
- Important symbols: `struct intel_gtt_driver` and global `intel_private`; setup/cleanup for gen1/gen2/i9xx/G33/G4x/Ironlake; exported APIs `intel_gmch_probe()`, `intel_gmch_enable_gtt()`, `intel_gmch_gtt_insert_page()`, `intel_gmch_gtt_insert_sg_entries()`, `intel_gmch_gtt_clear_range()`, `intel_gmch_remove()`.
- Dependencies: PCI/MMIO register access, DMA API and Intel IOMMU-aware mapping, AGP core helpers, `intel-agp.h` constants, and `drm/intel/intel-gtt.h`.
- Integration role: serves two consumers: fake-AGP bridge registration for early integrated graphics and direct GTT management for other Intel graphics code. It is the bridge between legacy AGP APIs and Intel integrated graphics memory translation hardware.
- Risks: large amount of generation-specific branching and global singleton state (`intel_private`) makes reentrancy/multi-device support limited; suspend/resume correctness depends on saved `PGETBL` and scratch page state; VT-d/DMA paths are subtle; visible `DBG("try unmapping %lu pages\n", (unsigned long)mem->page_count);` references undefined `mem`, which is at least a latent compile/debug hazard depending on `DBG`.
- Study notes: follow `intel_gmch_probe()` first, then `intel_gtt_init()`, then the fake-AGP insert/remove paths; distinguish GTT “mappable entries” from total entries and BIOS-stolen memory from runtime-mapped pages.

## `sources/bpf-next/drivers/char/agp/isoch.c`
- Purpose: AGP 3.5 resource allocation logic for isochronous and non-isochronous nodes behind an AGP 3.x bridge.
- Important symbols: temporary device descriptor `struct agp_3_5_dev`; sort helpers `agp_3_5_dev_list_insert()` / `agp_3_5_dev_list_sort()`; main entry `agp_3_5_enable()`; allocation algorithms `agp_3_5_isochronous_node_enable()` and `agp_3_5_nonisochronous_node_enable()`.
- Dependencies: PCI capability walking and AGP 3.x config register fields (`AGPNISTAT`, `AGPNICMD`, `AGPCMD`, `AGPSTAT`), plus `struct agp_bridge_data`.
- Integration role: called from `agp_generic_enable()` when a bridge reports AGP 3.5 capability; computes request queue and payload settings across all AGP devices under one host bridge.
- Risks: assumes all relevant devices are discoverable by global PCI scan and belong to the same AGP 3.x electrical domain; several calculations divide limited target resources across `ndevs`, so off-by-one/resource exhaustion behavior is important; dynamic list handling is manual.
- Study notes: understand this as policy code, not mapping code: it only distributes AGP bus transaction resources before normal command programming.

## `sources/bpf-next/drivers/char/agp/nvidia-agp.c`
- Purpose: NVIDIA nForce/nForce2 AGPGART host-bridge driver with custom aperture/GART layout and TLB flush behavior.
- Important symbols: `nvidia_private` secondary-device bundle; `nvidia_init_iorr()` for AMD K7 IORR setup; `nvidia_configure()`, `nvidia_insert_memory()`, `nvidia_remove_memory()`, `nvidia_tlbflush()`; driver table `nvidia_driver`; PCI probe/remove hooks.
- Dependencies: generic AGP core for most memory ops, PCI secondary function discovery, x86 MSR access for IORR, and chipset-specific aperture probing.
- Integration role: wraps NVIDIA chipset register programming around generic GATT allocation and page management, but overrides insert/remove because apertures smaller than 64M still use a full 64k directory with an offset window.
- Risks: architecture-specific `rdmsr/wrmsr` path ties it tightly to AMD K7-era behavior; probe fails if companion devices are missing; aperture MMIO mapping is fixed to `33 * PAGE_SIZE`; global private state again limits multiple bridges.
- Study notes: the key deviation from generic code is `pg_offset` and `num_active_entries`, which compensate for NVIDIA’s partial-aperture-with-full-directory hardware model.

## `sources/bpf-next/drivers/char/agp/parisc-agp.c`
- Purpose: PA-RISC HP Quicksilver/Pluto AGP GART driver built on top of the SBA IOMMU page directory.
- Important symbols: `parisc_agp_info`; fixed-size bridge driver `parisc_agp_driver`; IOMMU-backed GATT operations `parisc_agp_create_gatt_table()`, `parisc_agp_insert_memory()`, `parisc_agp_mask_memory()`, `parisc_agp_tlbflush()`; platform discovery `agp_ioc_init()`, `agp_lba_init()`, `parisc_agp_setup()`.
- Dependencies: PA-RISC platform headers (`parisc-device.h`, `ropes.h`), IOC/LBA MMIO registers, SBA page-directory format, and generic AGP alloc/free helpers.
- Integration role: adapts an existing IOMMU mapping area into an AGP aperture rather than allocating a standalone chipset GATT; uses a fake PCI bridge device for registration.
- Risks: relies on reserved SBA cookie validation and specific Pluto/Quicksilver topology; I/O page size can differ from CPU page size, so insert/remove expand one Linux page into multiple IO PDIR entries; endianness and cache-sync details are architecture-critical.
- Study notes: this is one of the clearest examples where AGP is effectively layered on an IOMMU, not a standalone AGP GART implementation.

## `sources/bpf-next/drivers/char/agp/sis-agp.c`
- Purpose: SiS AGPGART host-bridge driver with optional delayed enable workaround and optional AGP3 generic path selection.
- Important symbols: module params `agp_sis_force_delay` and `agp_sis_agp_spec`; `sis_fetch_size()`, `sis_configure()`, `sis_tlbflush()`, `sis_delayed_enable()`; mutable global `sis_driver`; `sis_get_driver()` capability/version switch.
- Dependencies: generic AGP helpers, `agp3_generic_*` functions from `generic.c`, PCI config space, and SiS device IDs.
- Integration role: mostly a thin register-programming layer over the generic AGP backend, with runtime mutation to switch between SiS-specific AGP2-style handling and generic AGP3 handling.
- Risks: `sis_driver` is modified globally at probe time, so multiple SiS bridges with different quirks would share mutable driver state; delayed-enable workaround is heuristic and user-overridable; resume calls the currently mutated global `sis_driver.configure()`.
- Study notes: focus on `sis_get_driver()` to understand how version probing and module params change the implementation path.

## `sources/bpf-next/drivers/char/agp/sworks-agp.c`
- Purpose: ServerWorks AGPGART driver for chipsets using a two-level GATT/page-directory structure and MMIO flush registers.
- Important symbols: `serverworks_page_map`, `serverworks_private`; page-map alloc/free helpers; `serverworks_create_gatt_table()` building page directory + per-table GATT pages; `serverworks_fetch_size()`, `serverworks_tlbflush()`, `serverworks_insert_memory()`, `serverworks_agp_enable()`.
- Dependencies: generic AGP page alloc/destroy helpers, x86 cache-attribute APIs, PCI MMIO/resource probing, and ServerWorks-specific memory-mapped control registers.
- Integration role: one of the few chipset drivers that cannot use generic GATT handling because hardware wants second-level GATT pages referenced from a page directory.
- Risks: multiple allocations and manual cleanup across page directory, scratch directory, and table array are easy to leak or partially initialize; code comments note missing posting flush in `serverworks_create_page_map()`; 64-bit BAR sanity checks simply disable AGP if upper bits are non-zero.
- Study notes: pay attention to the address macros `GET_PAGE_DIR_IDX()` and `GET_GATT_OFF()`; this file is primarily about address translation from aperture address to second-level GATT slot.

## `sources/bpf-next/drivers/char/agp/uninorth-agp.c`
- Purpose: Apple UniNorth/U3 AGP bridge driver for PowerMac systems, including custom GATT allocation, TLB invalidation, and PM hooks.
- Important symbols: globals `uninorth_rev`, `is_u3`, `scratch_value`, module param `aperture`; `uninorth_configure()`, `uninorth_insert_memory()`, `uninorth_tlbflush()`, `uninorth_agp_enable()`; custom GATT alloc/free `uninorth_create_gatt_table()` / `uninorth_free_gatt_table()`; PM helpers `agp_uninorth_suspend()` / `agp_uninorth_resume()`.
- Dependencies: OF device tree lookup, PowerPC cache maintenance and PMAC hooks, generic AGP alloc/destroy helpers, and UniNorth/U3 config registers.
- Integration role: provides Apple-specific aperture/GART behavior and platform power-management integration while still registering as a normal AGP bridge.
- Risks: `uninorth_configure()` forcibly sets `agp_bridge->gart_bus_addr = 0` as a hardware workaround; PM support bypasses normal PCI PM and is invoked by platform video code; aperture size parsing from module parameter is permissive but limited to table values.
- Study notes: distinguish legacy UniNorth from U3 via `is_u3`; GATT entries differ in format (`cpu_to_le32` vs high-bit physical-page encoding).

## `sources/bpf-next/drivers/char/agp/via-agp.c`
- Purpose: VIA AGPGART host-bridge driver supporting both classic and AGP3-era VIA chipsets.
- Important symbols: AGP2 path `via_fetch_size()`, `via_configure()`, `via_tlbflush()` and `via_driver`; AGP3 path `via_fetch_size_agp3()`, `via_configure_agp3()`, `via_tlbflush_agp3()` and `via_agp3_driver`; chipset/version selector `check_via_agp3()`.
- Dependencies: generic AGP backend, PCI config registers, `get_agp_version()` from generic code, and a large static PCI ID/name table.
- Integration role: thin register-programming layer that selects either old VIA aperture register semantics or newer AGP3 register block semantics before handing off to generic GATT/memory helpers.
- Risks: `via_agp3_driver.size_type` is set to `U8_APER_SIZE` while `via_fetch_size_agp3()` uses `A_SIZE_16(...)`, which looks inconsistent in the visible code; AGP3 detection depends on `VIA_AGPSEL` compatibility-mode bit and chipset quirks.
- Study notes: the main thing to verify when studying behavior is which driver table ends up installed after `check_via_agp3()`.

## `sources/bpf-next/drivers/char/apm-emulation.c`
- Purpose: userspace-visible APM emulation layer for systems without BIOS APM, built on Linux PM suspend/hibernate notifications.
- Important symbols: per-open state `struct apm_user` and `enum apm_suspend_state`; queue helpers; device ops `apm_read()`, `apm_poll()`, `apm_ioctl()`; kernel worker thread `kapmd`; PM notifier `apm_suspend_notifier()`; exported hook `apm_queue_event()`.
- Dependencies: miscdevice `/dev/apm_bios`, optional `/proc/apm`, PM notifier chain, freezer-aware waiting, and optional platform callback `apm_get_power_status`.
- Integration role: translates kernel PM events into old APM event semantics and coordinates userspace acknowledgements before suspend.
- Risks: suspend handshake is stateful and timing-sensitive; shared global queues plus per-user queues require careful state transitions; `wait_event_interruptible()` in `apm_read()` ignores negative wakeup return and then continues, which is subtle; one global worker serializes all queued APM events.
- Study notes: the most important logic is the suspend ACK state machine from `SUSPEND_PENDING` through `SUSPEND_ACKED/DONE`; read that together with `apm_suspend_notifier()`.

## `sources/bpf-next/drivers/char/applicom.c`
- Purpose: char driver for Applicom industrial communication boards over PCI and ISA, exposing a misc device `ac` with raw mailbox read/write/ioctl access.
- Important symbols: per-board array `apbs[]`; probe/register helpers `ac_register_board()`, `applicom_init()`; I/O paths `ac_write()`, `ac_read()`, `do_ac_read()`; IRQ handler `ac_interrupt()`; control path `ac_ioctl()`.
- Dependencies: PCI class scan and PCI IDs, optional ISA `mem`/`irq` module params, MMIO byte access only, wait queues for send/receive, and layout definitions from `applicom.h`.
- Integration role: talks almost directly to board shared memory and interrupt registers; user ABI is the raw `struct st_ram_io` plus `struct mailbox` payload contract.
- Risks: byte-at-a-time MMIO is required and easy to break with refactors; global arrays and counts cap support at eight boards; error accounting is inconsistent; visible bug: `ac_read()` computes `ret = do_ac_read(...)` but returns `tmp` (the ready flag, typically `2`) instead of the byte count, which would break normal read semantics.
- Study notes: treat this as a hardware mailbox protocol driver, not a stream device; `ac_ioctl()` commands are board-specific maintenance/debug operations with minimal abstraction.

## `sources/bpf-next/drivers/char/applicom.h`
- Purpose: board MMIO layout and userspace/kernel shared structures for the Applicom driver.
- Important symbols: RAM offsets like `DATA_TO_PC_READY`, `RAM_TO_PC`, `RAM_FROM_PC`, `RAM_IT_TO_PC`; message structures `struct mailbox` and `struct st_ram_io`.
- Dependencies: used directly by `applicom.c`; structure layout is effectively part of the driver ABI and board firmware protocol.
- Integration role: defines the fixed byte-level contract that `ac_read()`, `ac_write()`, and `ac_ioctl()` marshal to and from board memory.
- Risks: structure packing/layout assumptions are implicit; offsets are board-protocol constants and should not be “cleaned up” without hardware validation; typo-like hex constants such as `0x010`/`0x011` are harmless but worth reading carefully.
- Study notes: `struct mailbox` is the large payload copied to/from `RAM_FROM_PC` and `RAM_TO_PC`; `struct st_ram_io` mirrors the small control/status register window.

## `sources/bpf-next/drivers/char/bsr.c`
- Purpose: IBM POWER Barrier Synchronization Register char driver exposing special cache-inhibited synchronization registers via `mmap`.
- Important symbols: `struct bsr_dev`; sysfs attributes `bsr_size`, `bsr_stride`, `bsr_length`; device creation path `bsr_add_node()` / `bsr_create_devs()`; file ops `bsr_open()` and `bsr_mmap()`.
- Dependencies: Open Firmware compatible nodes `"ibm,bsr"`, resource translation via `of_address_to_resource()`, char-device registration, and noncached IO remapping.
- Integration role: enumerates BSR regions from firmware, creates `/dev/bsr*` character devices plus sysfs metadata, and lets userspace map the register area for low-latency synchronization.
- Risks: hardware requires byte stores only, but the driver cannot enforce userspace access width beyond documentation; small-region mapping has special-case 4K remap behavior; cleanup is all-or-nothing if any node creation fails.
- Study notes: the driver is intentionally minimal because the ABI is “map and use hardware directly”; the interesting logic is in OF property interpretation (`ibm,lock-stride`, `ibm,#lock-bytes`) and device naming by register width.
