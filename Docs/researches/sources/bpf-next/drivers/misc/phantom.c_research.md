# Research: sources/bpf-next/drivers/misc/phantom.c

Source group: `group-002309-a42fa2687a24`
Grouped report: `Docs/researches/groups/group-002309-a42fa2687a24_research.md`

Exact per-file section was not found in the grouped report; the full grouped report is retained below.

## `sources/bpf-next/drivers/misc/ocxl/link.c`
- Purpose: owns OpenCAPI link lifecycle, Shared Process Area (SPA) allocation, PASID/process-element (PE) programming, translation-fault IRQ handling, and per-link IRQ allocation.
- Important symbols: `struct ocxl_link`, `struct spa`, `struct pe_data`; SPA config bit macros (`SPA_CFG_*`), PE validity bit `SPA_PE_VALID`; exported API `ocxl_link_setup/release/add_pe/update_pe/remove_pe/irq_alloc/free_irq`.
- Dependencies: powerpc/OpenCAPI platform hooks (`pnv_ocxl_*`, `xive_native_*`, `copro_handle_mm_fault`, `hash_page_mm`), MMU notifier API, radix tree/RCU/workqueue infrastructure, tracepoints from `trace.h`.
- Integration role: this is the core hardware-facing link manager used by higher OCXL AFU/context code; it binds Linux `mm_struct`s to hardware PASIDs and keeps nest MMU/TLB state synchronized.
- Risks: single shared `spa->xsl_fault` work item means only one in-flight translation fault is modeled at a time; correctness depends on hardware serializing faults. `ocxl_link_remove_pe()` assumes AFU quiesced and intentionally does not flush the bottom half. Barrier placement (`mb()`) is critical before cache invalidation / hardware visibility.
- Study notes: follow fault flow `xsl_fault_handler()` -> `xsl_fault_handler_bh()` -> `copro_handle_mm_fault()`/`ack_irq()`. Also study user-vs-kernel context split in `calculate_cfg_state()` and MMU notifier invalidation in `arch_invalidate_secondary_tlbs()`.

## `sources/bpf-next/drivers/misc/ocxl/main.c`
- Purpose: minimal module init/exit for the OCXL stack.
- Important symbols: `init_ocxl()`, `exit_ocxl()`, `module_init/module_exit`.
- Dependencies: global powerpc capability `tlbie_capable`, OCXL file layer init/exit, and `ocxl_pci_driver`.
- Integration role: gates module load on required TLB invalidation capability, then brings up user-file support before registering the PCI driver.
- Risks: none complex here; startup ordering matters because PCI probe depends on file/device infrastructure already existing.
- Study notes: good entry point for boot sequence; real behavior lives in `pci.c`, file/context code, and link management.

## `sources/bpf-next/drivers/misc/ocxl/mmio.c`
- Purpose: exported helpers for AFU global MMIO reads/writes with endian handling and simple bit set/clear operations.
- Important symbols: `ocxl_global_mmio_{read,write,set,clear}{32,64}`; `enum ocxl_endian`; bounds check against `afu->config.global_mmio_size`.
- Dependencies: `struct ocxl_afu` from `ocxl_internal.h`; arch MMIO helpers `readl/readq/readl_be/readq_be` etc.
- Integration role: shared API for OCXL clients to access AFU global MMIO safely without open-coding endianness logic.
- Risks: `ocxl_global_mmio_clear64()` performs an unconditional trailing `writeq(tmp, ...)` after the endian-specific switch, which duplicates the write and is wrong for big-endian mode. Helpers do plain read-modify-write without locking; callers must serialize if registers are shared.
- Study notes: host-endian normalization is compile-time sensitive (`__BIG_ENDIAN__`). Compare `set64/clear64` carefully; `clear64` stands out as likely buggy.

## `sources/bpf-next/drivers/misc/ocxl/ocxl_internal.h`
- Purpose: internal OCXL driver ABI between source files; defines core driver structs and internal function prototypes.
- Important symbols: `struct ocxl_fn`, `struct ocxl_afu`, `struct ocxl_context`, `struct ocxl_process_element`, `MAX_IRQ_PER_LINK`, `enum ocxl_context_status`.
- Dependencies: Linux device/cdev/list/PCI types plus public `misc/ocxl.h`.
- Integration role: central schema tying PCI function discovery, AFU registration, file exposure, context state, PASID/ACTAG allocation, and link operations together.
- Risks: `struct ocxl_process_element` layout is hardware ABI; `link.c` enforces size `128` with `BUILD_BUG_ON`, so field changes are dangerous. Several counts/fields (`pasid_count`, `pasid_max`, `actag_enabled`) imply cross-file synchronization obligations.
- Study notes: this header is the best map of subsystem boundaries; unresolved functions here point to the unseen rest of the OCXL implementation.

## `sources/bpf-next/drivers/misc/ocxl/pasid.c`
- Purpose: simple range allocator/free list for PASID and ACTAG subranges per function.
- Important symbols: `struct id_range`, `range_alloc()`, `range_free()`, exported `ocxl_pasid_afu_*` and `ocxl_actag_afu_*`.
- Dependencies: linked-list APIs, `ocxl_fn` configuration fields (`max_pasid_log`, `actag_enabled`).
- Integration role: supplies contiguous hardware ID windows to AFUs within a PCI function.
- Risks: list ordering is assumed by `range_alloc()` and maintained via insertion before `pos`; correctness relies on exact-match frees. `max_pasid = 1 << max_pasid_log` looks like an exclusive upper bound but is passed straight as `max_id`, so off-by-one interpretation deserves checking against callers/hardware numbering.
- Study notes: allocator is first-fit over sorted ranges, not IDA/bitmap-based; fragmentation behavior is simple and deterministic.

## `sources/bpf-next/drivers/misc/ocxl/pci.c`
- Purpose: generic OCXL PCI probe/remove driver.
- Important symbols: `ocxl_pci_tbl`, `ocxl_probe()`, `ocxl_remove()`, exported `ocxl_pci_driver`.
- Dependencies: `ocxl_function_open/close`, `ocxl_function_afu_list`, file registration helpers.
- Integration role: opens a PCI function, enumerates its AFUs, and exposes each through the file layer; teardown unregisters AFUs then closes the function.
- Risks: probe logs AFU registration failures but still returns success, so partial availability is allowed. Cleanup is delegated into `ocxl_file_register_afu()`, which is not visible here.
- Study notes: use this with `main.c` to trace driver load path; per-AFU registration is intentionally best-effort.

## `sources/bpf-next/drivers/misc/ocxl/sysfs.c`
- Purpose: creates per-AFU sysfs attributes and a binary `global_mmio_area` file with read and mmap support.
- Important symbols: text attrs `global_mmio_size`, `pp_mmio_size`, `afu_version`, `contexts`, `reload_on_reset`; bin attr `global_mmio_area`; `global_mmio_fault()` and `global_mmio_mmap()`.
- Dependencies: `ocxl_file_info`, `ocxl_afu`, config get/set helpers, MMIO physical base fields `global_mmio_start/global_mmio_ptr`.
- Integration role: user-visible inspection/control plane for AFU properties and direct mapping of global MMIO.
- Risks: `global_mmio_read()` bounds-checks only `off`, not `off + count`, so it can over-read beyond the declared MMIO size. `contexts_show()` reads `pasid_count` without locking. Mapping exposes raw PFNs with uncached protection, so correctness depends on upstream resource setup.
- Study notes: `reload_on_reset` bridges to PCI config helpers; bin-attr mmap is the most security-sensitive surface here.

## `sources/bpf-next/drivers/misc/ocxl/trace.c`
- Purpose: tracepoint instantiation unit.
- Important symbols: `CREATE_TRACE_POINTS` before including `trace.h`.
- Dependencies: tracepoint infrastructure and the local trace header.
- Integration role: emits the actual tracepoint definitions once; all other files only include declarations.
- Risks: none beyond standard trace-header pattern requirements.
- Study notes: behavior is entirely defined in `trace.h`.

## `sources/bpf-next/drivers/misc/ocxl/trace.h`
- Purpose: defines OCXL tracepoints for MMU notifier activity, context add/remove, PASID termination, fault handling, and IRQ allocation/free/receive.
- Important symbols: `TRACE_EVENT`/`DECLARE_EVENT_CLASS` for `ocxl_mmu_notifier_range`, `ocxl_init_mmu_notifier`, `ocxl_context_add/remove`, `ocxl_fault/ocxl_fault_ack`, `ocxl_afu_irq_*`.
- Dependencies: Linux tracepoint macros; included by runtime OCXL code.
- Integration role: observability surface for diagnosing PASID lifecycle, translation faults, and interrupt allocation.
- Risks: trace arguments include raw SPA pointers and IDs; useful for debug but not stable ABI.
- Study notes: these names line up directly with calls in `link.c` and likely in unseen AFU IRQ code.

## `sources/bpf-next/drivers/misc/open-dice.c`
- Purpose: exposes a reserved-memory DICE blob through a misc device, lets users read its size, mmap the data, and trigger a wipe.
- Important symbols: `struct open_dice_drvdata`, `open_dice_wipe()`, `open_dice_read()`, `open_dice_write()`, `open_dice_mmap_prepare()`, platform probe/remove.
- Dependencies: reserved-memory lookup via DT, miscdevice, the newer `mmap_prepare`/`vm_area_desc` APIs, `devm_memremap`.
- Integration role: very small bridge between measured-boot firmware output and userspace consumers.
- Risks: wipe uses `MEMREMAP_WC` and zeroes the whole region under a mutex; readers/mappers are not synchronized against wipe beyond hardware memory coherence. Device naming uses a static index, so numbering is probe-order dependent.
- Study notes: mmap is intentionally read-only for shared mappings and marks pages `DONTCOPY`/`DONTDUMP` to reduce leakage.

## `sources/bpf-next/drivers/misc/pch_phub.c`
- Purpose: PCI driver for Intel EG20T / ROHM/LAPIS PHUB variants, exposing MAC and option-ROM access through sysfs and programming board-specific hub registers.
- Important symbols: large register-offset/magic-value set; `struct pch_phub_reg`; ROM helpers `pch_phub_read/write_serial_rom*`; sysfs attrs `pch_mac` and `pch_firmware`; `pch_phub_probe/remove`.
- Dependencies: PCI BAR/ROM mapping APIs, DMI and OF quirks, sysfs bin/text attributes, global `pch_phub_mutex`.
- Integration role: firmware/configuration utility driver for PHUB hardware rather than a normal runtime datapath driver.
- Risks: many hard-coded register constants and board/model branches; writes to serial ROM from sysfs are privileged and error-prone. `pch_phub_bin_read/write()` perform coarse size checks (`off` and `count` individually) rather than validating `off + count`, though loop logic bounds some cases. Driver is old-style and heavily imperative, so maintenance risk is high.
- Study notes: probe’s `driver_data` cases define the real per-device behavior; ROM/MAC layout differs materially across EG20T/ML72xx/ML7831.

## `sources/bpf-next/drivers/misc/pci_endpoint_test.c`
- Purpose: host-side test driver for PCI endpoint test functions, exposing ioctls through a misc device to exercise BARs, data transfer, interrupts, subrange mappings, and doorbells.
- Important symbols: register offsets/command/status bits, `struct pci_endpoint_test`, ioctl dispatcher `pci_endpoint_test_ioctl()`, transfer helpers `*_read/write/copy`, IRQ setup helpers, BAR test/subrange test logic.
- Dependencies: public UAPI `linux/pcitest.h`, PCI/MSI/MSI-X APIs, DMA mapping, completion/miscdevice/IDA infrastructure.
- Integration role: validation harness for endpoint-controller implementations and endpoint firmware; the EP is expected to implement the shared MMIO test protocol.
- Risks: many operations block on IRQ completion with fixed 1s timeouts and trust EP firmware status bits. `dma_set_mask_and_coherent()` return value is ignored. Doorbell path trusts BAR index/offset provided by EP. Behavior differs by device-specific `driver_data` for BAR placement/alignment.
- Study notes: protocol is register-driven: host programs SRC/DST/SIZE/FLAGS/IRQ registers, writes a command, waits for interrupt, then checks `STATUS`. `CAP_*` bits gate optional features like subrange mapping and dynamic inbound doorbells.

## `sources/bpf-next/drivers/misc/pvpanic/Kconfig`
- Purpose: Kconfig for the pvpanic core and transport drivers.
- Important symbols: `PVPANIC`, `PVPANIC_MMIO`, `PVPANIC_PCI`.
- Dependencies: `HAS_IOMEM`, `ACPI || OF`, and `PCI`.
- Integration role: splits common pvpanic logic from MMIO and PCI frontends.
- Risks: none in code; note `PVPANIC` itself is `bool`, so transports depend on it rather than selecting it.
- Study notes: `PVPANIC_MMIO` and `PVPANIC_PCI` both build the shared `pvpanic.o`.

## `sources/bpf-next/drivers/misc/pvpanic/Makefile`
- Purpose: build wiring for pvpanic core plus MMIO/PCI frontends.
- Important symbols: `obj-$(CONFIG_PVPANIC_MMIO)` and `obj-$(CONFIG_PVPANIC_PCI)`.
- Dependencies: both transport configs pull in `pvpanic.o`.
- Integration role: ensures the common implementation is linked once per enabled transport module/builtin target.
- Risks: none visible; standard split-object composition.
- Study notes: helpful for understanding that `pvpanic.c` is transport-agnostic.

## `sources/bpf-next/drivers/misc/pvpanic/pvpanic-mmio.c`
- Purpose: MMIO/IO-port transport for pvpanic via platform devices.
- Important symbols: `pvpanic_mmio_probe()`, OF match `"qemu,pvpanic-mmio"`, ACPI ID `"QEMU0001"`.
- Dependencies: `platform_get_mem_or_io()`, `devm_ioport_map()` / `devm_ioremap_resource()`, common `devm_pvpanic_probe()`, `pvpanic_dev_groups`.
- Integration role: resolves the register base from firmware-described resources and hands it to the common pvpanic core.
- Risks: only one resource is expected and must be either IO or MEM; otherwise probe fails.
- Study notes: nice example of dual IORESOURCE_IO / IORESOURCE_MEM support feeding the same core API.

## `sources/bpf-next/drivers/misc/pvpanic/pvpanic-pci.c`
- Purpose: PCI transport for pvpanic.
- Important symbols: Red Hat device ID `0x0011`, `pvpanic_pci_probe()`, `pvpanic_pci_driver`.
- Dependencies: managed PCI enable/iomap helpers and common `devm_pvpanic_probe()`.
- Integration role: maps BAR0 and reuses the common event-sending/sysfs logic from `pvpanic.c`.
- Risks: assumes BAR0 exists and is directly usable as the single-byte pvpanic register space.
- Study notes: very thin wrapper; most interesting behavior is in the common core.

## `sources/bpf-next/drivers/misc/pvpanic/pvpanic.c`
- Purpose: common pvpanic core managing device instances, panic/shutdown notification, and sysfs-configurable event masks.
- Important symbols: `struct pvpanic_instance`, global `pvpanic_list`/`pvpanic_lock`, `pvpanic_send_event()`, panic notifier `pvpanic_panic_nb`, sysfs attrs `capability` and `events`, exported `devm_pvpanic_probe()`.
- Dependencies: panic notifier chain, sys-off handler API, MMIO byte writes, sysfs groups, transport frontends.
- Integration role: centralizes event routing so multiple pvpanic devices can exist and all receive enabled events.
- Risks: `pvpanic_send_event()` uses `spin_trylock`; if lock contention occurs during panic/shutdown, the event is silently dropped. `events_store()` updates `pi->events` without locking, though races are likely benign. Capability is initialized by reading device register bits and masking known event flags.
- Study notes: shutdown notification is dynamically registered/unregistered via `pvpanic_synchronize_sys_off_handler()` depending on whether `PVPANIC_SHUTDOWN` is enabled.

## `sources/bpf-next/drivers/misc/pvpanic/pvpanic.h`
- Purpose: tiny internal header for the pvpanic core API.
- Important symbols: `devm_pvpanic_probe()`, `pvpanic_dev_groups`.
- Dependencies: `struct device`, attribute-group forward declarations.
- Integration role: contract between common core and PCI/MMIO frontends.
- Risks: none.
- Study notes: deliberately minimal to keep transports thin.

## `sources/bpf-next/drivers/misc/qcom-coincell.c`
- Purpose: DT-driven Qualcomm PMIC coin-cell charger configuration driver.
- Important symbols: `struct qcom_coincell`, register offsets `RSET/VSET/ENABLE`, mapping tables `qcom_rset_map` and `qcom_vset_map`, `qcom_coincell_chgr_config()`.
- Dependencies: parent regmap, OF properties `reg`, `qcom,rset-ohms`, `qcom,vset-millivolts`, `qcom,charger-disable`.
- Integration role: one-shot platform probe that programs PMIC registers and exits; no runtime interface.
- Risks: only exact property values from the small mapping tables are accepted. A bad DT `reg` base mainly surfaces as write failures. No persistent driver state is kept after probe.
- Study notes: configuration is write-only except for error handling; disabling skips all other parameter validation.

## `sources/bpf-next/drivers/misc/rp1/Kconfig`
- Purpose: Kconfig for Raspberry Pi RP1 PCI misc driver.
- Important symbols: `CONFIG_MISC_RP1`.
- Dependencies: `OF_IRQ` and `PCI_MSI`.
- Integration role: enables the RP1 host-side PCI/IRQ-domain bootstrap driver used on Raspberry Pi 5.
- Risks: text notes the driver enables DT nodes after PCIe endpoint configuration, so firmware/device-tree coordination is assumed.
- Study notes: only one object is built, `rp1_pci.o`.

## `sources/bpf-next/drivers/misc/rp1/Makefile`
- Purpose: build rule for RP1 driver.
- Important symbols: `obj-$(CONFIG_MISC_RP1) += rp1_pci.o`.
- Dependencies: `CONFIG_MISC_RP1`.
- Integration role: single-file driver build.
- Risks: none.
- Study notes: confirms the subsystem is self-contained in one source file here.

## `sources/bpf-next/drivers/misc/rp1/rp1_pci.c`
- Purpose: PCI bootstrap driver for RP1 that allocates MSI-X vectors, builds an IRQ domain over them, configures IRQ ACK/enable registers, and populates child platform devices from DT.
- Important symbols: `struct rp1_dev`, MSI-X register helpers `msix_cfg_set/clr`, IRQ chip callbacks, `rp1_chained_handle_irq()`, `rp1_domain_ops`, `rp1_probe/remove`.
- Dependencies: PCI MSI-X APIs, irqdomain/chained-IRQ framework, OF population, BAR1 MMIO window.
- Integration role: bridges a PCIe endpoint into a normal OF-described interrupt tree so RP1 subdevices can probe as platform devices.
- Risks: `rp1_chained_handle_irq()` derives `hwirq` from `desc->irq_data.hwirq & RP1_HW_IRQ_MASK`; correctness depends on MSI-X vector numbering matching 0..60. `pcie_irqds` is populated during IRQ-domain translation, so masking/unmasking assumes every mapped child IRQ has already been translated. Level-triggered IRQ ACK behavior is driver-managed via `MSIX_CFG_IACK_EN/IACK`.
- Study notes: bring-up sequence is: enable PCI -> map BAR1 -> allocate exactly `RP1_INT_END` MSI-X vectors -> create linear domain -> map each HWIRQ -> chain each PCI vector -> populate OF children.

## `sources/bpf-next/drivers/misc/rpmb-core.c`
- Purpose: core RPMB class device infrastructure for registering RPMB partitions and routing frame traffic to provider backends.
- Important symbols: `rpmb_dev_get/put`, `rpmb_route_frames()`, `rpmb_dev_find_device()`, `rpmb_interface_register/unregister()`, `rpmb_dev_register/unregister()`, `rpmb_class`.
- Dependencies: generic device model, class interfaces, IDA, `struct rpmb_descr` callback `route_frames`.
- Integration role: common subsystem layer that provider drivers register into and client interfaces can discover against.
- Risks: `rpmb_route_frames()` only validates non-null/non-zero buffers, not frame-format correctness. Lifetime is fully device-model based; callers must pair `rpmb_dev_find_device()` with `rpmb_dev_put()`.
- Study notes: `dev_id` from the provider description is copied at registration time, so backend-provided identity becomes stable across provider teardown.

## `sources/bpf-next/drivers/misc/sgi-gru/Makefile`
- Purpose: build rules for the SGI GRU driver.
- Important symbols: `ccflags-$(CONFIG_SGI_GRU_DEBUG) := -DDEBUG`, aggregate object `gru.o`, component list `grufile.o grumain.o grufault.o grutlbpurge.o gruprocfs.o grukservices.o gruhandles.o grukdump.o`.
- Dependencies: `CONFIG_SGI_GRU` and optional debug config.
- Integration role: shows the GRU driver is a multi-file subsystem with fault handling, procfs, kernel services, handle ops, and dump tooling.
- Risks: none directly; debug compilation changes behavior via `DEBUG`.
- Study notes: only a subset of the full GRU implementation is visible in this work item.

## `sources/bpf-next/drivers/misc/sgi-gru/gru.h`
- Purpose: top-level architectural constants and a few user-facing GRU data structures/options.
- Important symbols: cacheline/stride constants, `GRU_GSEG_PAGESIZE`, `struct gru_chiplet_info`, `struct gru_gseg_statistics`, `GRU_OPT_MISS_*`.
- Dependencies: x86_64-only build path; non-x86_64 hard-fails.
- Integration role: shared architectural vocabulary between driver internals and userspace-facing APIs.
- Risks: architecture lock-in is explicit. Miss-handling option bits are semantically important for user/kernel fault-routing behavior.
- Study notes: `GRU_OPT_MISS_*` is the key knob later consumed by context creation and fault handling.

## `sources/bpf-next/drivers/misc/sgi-gru/gru_instructions.h`
- Purpose: GRU instruction encoding definitions plus inline helpers to build, start, and inspect GRU control-block operations.
- Important symbols: `struct gru_instruction_bits`, `struct gru_instruction`, opcode/exopcode/xtype/IAA/IMA constants, inline issuers like `gru_vload`, `gru_bcopy`, `gru_gamerr`, `gru_start_instruction`, status helpers `gru_check_status`, `gru_wait`.
- Dependencies: architecture-specific cache flush/store ordering, external slow-path helpers `gru_check_status_proc`, `gru_wait_proc`, `gru_get_cb_exception_detail`.
- Integration role: low-level command ABI between CPU code and GRU hardware mapped memory.
- Risks: heavy reliance on packed bitfield layout and exact hardware semantics; portability is intentionally nonexistent. Command start ordering is subtle: ordered store of low word, `mb()`, then cache flush.
- Study notes: treat this header as hardware ISA documentation. The inline helpers write fields first, then arm execution via the low 64-bit command word.

## `sources/bpf-next/drivers/misc/sgi-gru/grufault.c`
- Purpose: handles GRU-detected TLB misses both from interrupt context (FMM) and user polling/context calls (UPM), including virtual-to-physical translation and TLB drop-in.
- Important symbols: `gru_find_vma()`, `gru_find_lock_gts()`, `gru_vtop()`, `gru_try_dropin()`, interrupt handlers `gru0_intr/gru1_intr/gru_intr_mblade`, user entry points `gru_handle_user_call_os`, `gru_get_exception_detail`, `gru_user_unload_context`, `gru_user_flush_tlb`, `gru_set_context_option`.
- Dependencies: GRU state/thread tables from unseen headers, `gruhandles.h` TFH/CBE helpers, Linux MM/GUP/PTE walkers, UV GPA translation, wait queues and mmap locks.
- Integration role: this is the hard part of GRU virtualization: it resolves GRU TLB faults back into Linux mappings and restarts hardware instructions.
- Risks: atomic fault handling can fall back to user-polling mode when locks or page state prevent safe resolution. Correctness depends on GRU hardware race-elimination between invalidates and drop-ins, which the code documents but cannot enforce. Direct page-table walk in `atomic_pte_lookup()` is arch- and hugepage-sensitive.
- Study notes: follow `gru_try_dropin()` carefully; it is the central state machine with distinct fail paths (`no_asid`, `upm`, `invalid`, `range_active`). `gru_preload_tlb()` optimizes BCOPY only.

## `sources/bpf-next/drivers/misc/sgi-gru/grufile.c`
- Purpose: module init/exit, misc device/file ops, VMA setup/teardown, context-creation ioctl path, GRU discovery, table allocation, and interrupt setup.
- Important symbols: global GRU topology state (`gru_base`, `gru_start_paddr`, `gru_max_gids`), `gru_file_mmap()`, `gru_vma_close()`, ioctl dispatcher `gru_file_unlocked_ioctl()`, `gru_init_tables()`, `gru_setup_tlb_irqs()`, `gru_init()/gru_exit()`, `gru_vm_ops`.
- Dependencies: UV platform detection/MMRs/IRQ APIs, miscdevice/procfs, unseen helpers for context allocation/unload/proc/kernel services.
- Integration role: subsystem root for userspace access (`/dev/gru`) and hardware bring-up across all GRU chiplets in the machine.
- Risks: strongly platform-specific (`is_uv_system()` and hub revision check). Resource accounting derives `max_user_cbrs/max_user_dsr_bytes` from the minimum across detected chiplets, so topology matters. IRQ setup has a fairly manual unwind path.
- Study notes: use this file for lifecycle: detect platform -> register misc device/proc -> build per-blade/per-chiplet tables -> install TLB IRQs.

## `sources/bpf-next/drivers/misc/sgi-gru/gruhandles.c`
- Purpose: issues kernel-side MCS handle operations for GRU context configuration, TLB invalidation, and fault-handle commands, with timeout accounting.
- Important symbols: `cch_allocate/start/interrupt/deallocate/interupt_sync`, `tgh_invalidate`, `tfh_write_only`, `tfh_write_restart`, `tfh_user_polling_mode`, `tfh_exception`, internal `start_instruction()` and `wait_instruction_complete()`.
- Dependencies: handle layouts from `gruhandles.h`, timing via TSC, cache flush helpers.
- Integration role: execution engine for the higher-level GRU code; all handle programming funnels through here.
- Risks: timeout path panics the kernel via `report_instruction_timeout()`. `GET_MSEG_HANDLE_STATUS` assumes a fixed handle bit layout. Statistics updates are lockless except for atomics on count/total; `max` is not atomic.
- Study notes: distinction between `WRITE_ONLY` and `WRITE_RESTART` on TFH matters to fault flow. `sync_core()` after allocate/deallocate prevents speculative use of newly mapped/unmapped GSEG memory.

## `sources/bpf-next/drivers/misc/sgi-gru/gruhandles.h`
- Purpose: GRU memory-map constants, handle structure layouts, enum definitions for hardware commands/status/causes, and helper address macros.
- Important symbols: `GRU_*_BASE`, counts like `GRU_NUM_CBE/TFH/CCH`, `struct gru_tlb_fault_map`, `gru_tlb_global_handle`, `gru_tlb_fault_handle`, `gru_context_configuration_handle`, `gru_control_block_extended`, helper macros `GRU_PAGESIZE`, `GRU_SIZEAVAIL`.
- Dependencies: architectural constants from `gru.h`; consumed across the GRU implementation.
- Integration role: primary hardware ABI description for mapped GRU handle space.
- Risks: bitfield-packed handle structs are hardware-contract critical. Macros like `TYPE_IS`, `GSEGPOFF`, `GRUBASE`, and address calculators underpin many pointer conversions; misuse would corrupt hardware communication.
- Study notes: `gru_tfh_to_cbe()` shows the fixed relative layout between TFH and CBE regions. Read this together with `gru_instructions.h` to understand control vs fault handles.

## `sources/bpf-next/drivers/misc/sgi-gru/grukdump.c`
- Purpose: user-requested dumping of GRU chiplet state, including TFMs, TGHs, CCHs, CBs, TFHs, CBEs, and optional data-segment contents.
- Important symbols: `gru_dump_chiplet_request()`, `gru_dump_tfm()`, `gru_dump_tgh()`, `gru_dump_context()`, `gru_dump_context_data()`, `gru_user_copy_handle()`.
- Dependencies: GRU handle/table helpers, userspace copy APIs, `array_index_nospec()` for bounded gid selection.
- Integration role: diagnostic/introspection path layered on top of live GRU mapped state.
- Risks: dump correctness depends on optional CCH locking and optional CBR cache flushing. Buffer sizing is checked incrementally, but callers must provide enough space for variable-size dumps. Live-state races are only partially mitigated.
- Study notes: `lock_cch` and `flush_cbrs` in the request materially affect fidelity. Header fields capture owner PID, VMA base, counts, and whether the CCH was successfully locked.
