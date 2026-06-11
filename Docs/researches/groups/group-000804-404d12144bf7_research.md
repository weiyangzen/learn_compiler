## `sources/bpf-next/arch/parisc/kernel/pacache.S`
- Purpose: central PA-RISC assembly for local TLB/cache maintenance plus fast page clear/copy helpers. It implements whole-TLB flushes, page/range cache flush/purge helpers, user-alias page operations, and space-register hashing disable logic.
- Important symbols/configuration: `flush_tlb_all_local`, `flush_instruction_cache_local`, `flush_data_cache_local`, `clear_page_asm`, `copy_page_asm`, `copy_user_page_asm`, `clear_user_page_asm`, `flush_*cache*_page*_asm`, `flush_*cache*_range_asm`, `disable_sr_hashing_asm`. Behavior is heavily split by `CONFIG_64BIT`, `CONFIG_PA20`, and `ALTERNATIVE` patch sites such as `ALT_COND_NO_SPLIT_TLB`, `ALT_COND_NO_ICACHE`, `ALT_COND_NO_DCACHE`, `ALT_COND_RUN_ON_QEMU`.
- Dependencies: relies on PA-RISC control-register/PSW macros from `<asm/*>` headers, imported data symbols such as `cache_info`, `dcache_stride`, `icache_stride`, and kernel constants like `PAGE_SIZE`, `TMPALIAS_MAP_START`, `PAGE_SHIFT`, `KERNEL_PSW`, `REAL_MODE_PSW`.
- Integration role: this is the low-level backend for higher-level cache/TLB APIs used by text patching, DMA sync, page management, and alias-safe user page operations. `parisc_ksyms.c` explicitly exports `clear_page_asm` and `copy_page_asm`.
- Risks: real-mode transitions with `rfi` are fragile and erratum-sensitive; many loops assume cache geometry metadata is correct; comments note hard-coded alias assumptions (max 4 MB alias boundary); temporary alias handling depends on miss handlers knowing register conventions (`%r26`, `%r23`); QEMU alternative path intentionally changes semantics to a single `pdtlbe`.
- Study notes: read this as several families of helpers rather than one flow. The `cache_info`-driven loops explain how generic kernel code avoids baking cache/TLB geometry into C. The alias-page helpers are especially important for understanding PA-RISC synonym handling.

## `sources/bpf-next/arch/parisc/kernel/parisc_ksyms.c`
- Purpose: exports PA-RISC-specific symbols so loadable modules can link against arch helpers, compiler runtime routines, tracing hooks, and page primitives.
- Important symbols/configuration: exports atomic helpers (`__xchg*`, `__cmpxchg*`, `__atomic_hash` on SMP), user helper `lclear_user`, 32-bit-only `$global$` and `$$dyncall`, libgcc-style helpers (`__ashrdi3`, `__muldi3`, `__ucmpdi2`, 64-bit divide/mod helpers under `CONFIG_64BIT`), function pointer canonicalizer, `_mcount` under `CONFIG_FUNCTION_TRACER`, and `clear_page_asm` / `copy_page_asm`.
- Dependencies: standard module export machinery, arch atomic/uaccess/io headers, and externally defined assembly/compiler helper symbols.
- Integration role: provides the ABI surface between core arch code and modules. Without these exports, PA-RISC modules would fail to resolve compiler-emitted helper calls or architecture-specific primitives.
- Risks: symbol set is configuration-sensitive; module compatibility depends on exact exported helper names, including unusual PA-RISC symbols like `$$divU_10` and `$global$`.
- Study notes: this file is mostly an inventory. The interesting part is what it reveals about PA-RISC module/runtime needs: custom arithmetic helpers, special function pointer comparison logic, and assembly page primitives.

## `sources/bpf-next/arch/parisc/kernel/patch.c`
- Purpose: runtime text patching for read-only kernel or module text, including safe remapping through fixmap when strict RWX protections prevent direct writes.
- Important symbols/configuration: `patch_map()`, `patch_unmap()`, `__patch_text_multiple()`, `__patch_text()`, `patch_text()`, `patch_text_multiple()`, `patch_text_stop_machine()`. `patch_lock` serializes fixmap use. Mapping choice depends on `CONFIG_STRICT_MODULE_RWX` and `CONFIG_STRICT_KERNEL_RWX`.
- Dependencies: cache/TLB helpers from `<asm/cacheflush.h>`, fixmap APIs, `core_kernel_text()`, `vmalloc_to_page()`, `virt_to_page()`, and `stop_machine_cpuslocked()`.
- Integration role: arch backend for live instruction replacement, likely consumed by jump-label, kprobes, alternatives, or tracing code. It explicitly flushes D-cache, I-cache, and TLBs around writes.
- Risks: only writes in 4-byte chunks and assumes instruction alignment; crossing a page boundary triggers remap logic that must flush the temporary alias correctly; correctness depends on stop-machine use for global patching and on cache/TLB maintenance ordering.
- Study notes: the key idea is “write through a temporary writable alias, then flush aliases.” `__patch_text_multiple()` is the core path; the public wrappers mainly add stop-machine synchronization.

## `sources/bpf-next/arch/parisc/kernel/pci-dma.c`
- Purpose: dynamic DMA mapping support for PA-RISC 1.1 systems without I/O TLB hardware, using uncached kernel mappings and a software-managed virtual mapping area.
- Important symbols/configuration: uncached page-table builders (`map_pte_uncached`, `map_pmd_uncached`, `map_uncached_pages`, unmap counterparts), resource-map allocator/free logic (`pcxl_alloc_range`, `pcxl_free_range`), init/proc reporting, and DMA hooks `arch_dma_alloc`, `arch_dma_free`, `arch_sync_dma_for_device`, `arch_sync_dma_for_cpu`. Feature is effectively gated by `boot_cpu_data.cpu_type == pcxl || pcxl2`.
- Dependencies: page-table APIs, `pdtlb()`/TLB purge macros, cache flush helpers, `PCXL_DMA_MAP_SIZE`, `DMA_CHUNK_SIZE`, procfs, and physical/virtual address conversion helpers.
- Integration role: supplies arch DMA allocation/sync callbacks for older PA-RISC PCI platforms, mapping normal pages into an uncached alias region so devices can DMA coherently enough without hardware translation.
- Risks: allocator only handles requests up to 32 pages and panics on exhaustion or oversized requests; bitmap math is compact but nontrivial; uncached mapping install/removal is manual and TLB-sensitive; CPU-type gating means callers must not assume availability on newer CPUs.
- Study notes: the distinctive design is a software bitmap over a reserved alias range plus explicit uncached PTE creation. The procfs stats make it easier to inspect allocator pressure on affected systems.

## `sources/bpf-next/arch/parisc/kernel/pci.c`
- Purpose: PA-RISC PCI BIOS/port-space glue, including host-bus-adapter registration, I/O port dispatch, bridge setup, resource alignment, and device enable policy.
- Important symbols/configuration: global ops pointers `pci_port` and `pci_bios`; port trampolines `inb/inw/inl` and `outb/outw/outl`; init/fixup helpers `pcibios_init`, `pcibios_fixup_bus`, `pcibios_set_master`, `pcibios_init_bridge`, `pcibios_align_resource`, `pcibios_enable_device`, `pcibios_register_hba`. `CONFIG_EISA` reserves bus 0 semantics for EISA access.
- Dependencies: generic PCI core, EISA helpers, PA-RISC I/O conventions (`PCI_PORT_HBA`, `PCI_PORT_ADDR`), and host bridge specific ops provided elsewhere.
- Integration role: bridges Linux generic PCI code to PA-RISC firmware and bus-controller implementations. The port I/O wrappers are the user-visible compatibility layer for legacy drivers.
- Risks: `PCI_HBA_MAX` is fixed at 32; port-space correctness depends on proper HBA registration and address encoding; some behavior is delegated through nullable firmware ops and emits only warnings if missing.
- Study notes: the most PA-RISC-specific aspect is multiplexing EISA and PCI port space through the same API, with bus 0 reserved for EISA. Resource alignment is conservative and driven by `PCIBIOS_MIN_IO/MEM`.

## `sources/bpf-next/arch/parisc/kernel/pdc_chassis.c`
- Purpose: sends chassis status codes to firmware and optionally exposes chassis warning state via procfs.
- Important symbols/configuration: boot parameter parser `pdc_chassis_setup` (`pdcchassis=`), notifier callbacks `pdc_chassis_panic_event` and `pdc_chassis_reboot_event`, init entry `parisc_pdc_chassis_init`, public status sender `pdc_chassis_send_status`, optional proc reader `pdc_chassis_warn_show`. Behavior is gated by `CONFIG_PDC_CHASSIS`, `CONFIG_PDC_CHASSIS_WARN`, `CONFIG_PROC_FS`, `CONFIG_64BIT`, and `CONFIG_CHASSIS_LCD_LED`.
- Dependencies: PDC/PAT firmware interfaces, panic/reboot notifier chains, LED/LCD support, and procfs.
- Integration role: ties kernel lifecycle events to firmware-visible chassis state, so panic/reboot/shutdown state can surface on management hardware or front-panel displays.
- Risks: support matrix is narrow and split between PAT 64-bit machines and older non-PAT chassis-display calls; unsupported message types return `-1`; proc warning support may be absent on some systems and is discovered at runtime.
- Study notes: the file is mostly policy around firmware hooks. The mapping from `PDC_CHASSIS_DIRECT_*` to PAT log messages or legacy display codes is the key reference.

## `sources/bpf-next/arch/parisc/kernel/pdc_cons.c`
- Purpose: early console backend using PDC firmware for boot-time output, with optional KGDB polling support.
- Important symbols/configuration: `pdc_console_write`, `pdc_earlycon_setup`, and KGDB hooks `kgdb_pdc_read_char` / `kgdb_pdc_write_char` under `CONFIG_KGDB`. Registered via `EARLYCON_DECLARE(pdc, pdc_earlycon_setup)`.
- Dependencies: PDC IODC helpers (`pdc_iodc_print`, `pdc_iodc_getc`), `PAGE0` firmware data, console/earlycon core, and KGDB infrastructure.
- Integration role: provides very early text output before regular console drivers are ready. It also mirrors console configuration from `mem_cons` to `mem_kbd` on duplex firmware setups.
- Risks: write path loops until firmware reports all bytes written; console behavior depends on firmware correctness and `PAGE0` contents; KGDB write is intentionally a no-op, so only input polling is active here.
- Study notes: this is a minimal firmware bridge, not a full tty driver. The duplex console-to-keyboard structure copy is an easy detail to miss.

## `sources/bpf-next/arch/parisc/kernel/pdt.c`
- Purpose: firmware Page Deallocation Table support, used to discover and react to bad physical memory reported by PDC/PAT.
- Important symbols/configuration: `pdt_type` state machine (`PDT_NONE`, `PDT_PDC`, `PDT_PAT_NEW`, `PDT_PAT_CELL`), `pdt_status`, static `pdt_entry[]`, init path `pdc_pdt_init`, polling thread `pdt_mainloop`, and `arch_report_meminfo`. Polling interval shifts between `PDT_POLL_INTERVAL_DEFAULT` and `_SHORT`.
- Dependencies: PDC/PAT memory-reporting calls, memblock reservation, initrd bounds, optional `CONFIG_MEMORY_FAILURE`, procfs meminfo integration, and unwind/section/page-table helpers for address checks.
- Integration role: during boot it reserves bad pages so the kernel will not allocate them; later it spawns `kpdtd` to poll for new firmware-reported errors and escalate via `memory_failure()` or `soft_offline_page()`.
- Risks: behavior differs materially between PAT and non-PAT firmware formats; entry mask semantics depend on `pdt_type`; late errors are only fully handled with `CONFIG_MEMORY_FAILURE`; bad memory inside the kernel image or initrd is only reported, not repaired.
- Study notes: the file cleanly separates “discover table format,” “read current entries,” and “poll for new entries.” The `PDT_ADDR_*` macros are essential for decoding the packed firmware address/error bits.

## `sources/bpf-next/arch/parisc/kernel/perf.c`
- Purpose: legacy PA-RISC performance-counter driver for PCX-U/PCX-W family CPUs, exposed as a misc device and programmed through “intrigue” diagnostic registers.
- Important symbols/configuration: interface selection via `perf_processor_interface` (`ONYX_INTF`, `CUDA_INTF`), open/close serialization with `perf_enabled`, RDR metadata tables `perf_rdr_tbl_U/W`, writable RDR lists `perf_rdrs_U/W`, bitmask tables `perf_bitmasks` and `_piranha`, file ops (`perf_open`, `perf_write`, `perf_ioctl`), programming helpers (`perf_config`, `perf_stop_counters`, `perf_rdr_read_ubuf`, `perf_rdr_clear`, `perf_write_image`, `perf_rdr_write`). `perf_images.h` supplies the canned images.
- Dependencies: miscdevice/proc/uaccess infrastructure, PA-RISC CPU type data, Runway MMIO, and assembly helpers from `perf_asm.S`.
- Integration role: user space writes a 32-bit image selector, the driver picks a canned microcode/config image, programs RDRs plus Runway registers, and later exposes counter snapshots via ioctl.
- Risks: single-open design, no obvious SMP affinity enforcement beyond comments, multiple raw `printk()` debug traces remain in hot paths, `perf_write_image()` `ioremap()`s without a visible `iounmap()`, and safety is based on trusted built-in images rather than arbitrary user-supplied payloads.
- Study notes: focus on the RDR abstraction. The tables describe widths/word counts/write-control masks, and the driver merges image bits with existing hardware state before shifting them into diagnostic registers.

## `sources/bpf-next/arch/parisc/kernel/perf_asm.S`
- Purpose: low-level assembly backend for the legacy perf driver, handling enable/disable of counters and bit-serial reads/writes of remote diagnose registers (RDRs) on PCX-U and PCX-W class CPUs.
- Important symbols/configuration: `perf_intrigue_enable_perf_counters`, `perf_intrigue_disable_perf_counters`, `perf_rdr_shift_in_W`, `perf_rdr_shift_out_W`, `perf_rdr_shift_in_U`, `perf_rdr_shift_out_U`. Macros encode raw `mtdiag/mfdiag/stdiag/sfdiag` instructions, and `DR2_SLOW_RET` is explicitly set for remote-diagnose timing rules.
- Dependencies: PA-RISC assembly/linkage macros and the C-side expectations in `perf.c` about calling conventions and returned 64-bit chunks.
- Integration role: this file is the only code that directly speaks the diagnostic-register protocol. `perf.c` builds logical RDR images; this file performs the hardware shifts and per-RDR access sequences.
- Risks: the large computed-branch dispatch tables are highly CPU-specific and difficult to audit; many RDRs have custom “read then immediately write back” sequences to avoid unsafe transient states; correctness depends on exact ERS timing/nop/sync patterns.
- Study notes: treat the `_U` and `_W` implementations separately. The main conceptual model is: load staging register, branch to RDR-specific micro-sequence, shift data in/out, then restore DR2.

## `sources/bpf-next/arch/parisc/kernel/perf_event.c`
- Purpose: minimal perf-events callchain support for PA-RISC kernel stack unwinding.
- Important symbols/configuration: single function `perf_callchain_kernel`.
- Dependencies: perf core callchain API plus PA-RISC unwind support from `<asm/unwind.h>`.
- Integration role: when perf samples kernel execution, this walks frames from `current` and stores instruction pointers until unwind failure, zero IP, non-kernel text, or perf buffer saturation.
- Risks: ignores the passed `regs` and instead initializes unwind from `current`; that is simple but may limit fidelity in some asynchronous contexts.
- Study notes: this is intentionally small. The main detail is the stop conditions: unwind error, `info.ip == 0`, non-kernel IP, or `perf_callchain_store()` refusal.

## `sources/bpf-next/arch/parisc/kernel/perf_images.h`
- Purpose: built-in performance-monitor configuration images for the legacy perf driver, covering both Onyx/PCX-U (`onyx_images`) and Cuda/PCX-W (`cuda_images`) interfaces.
- Important symbols/configuration: `PCXU_IMAGE_SIZE`, `PCXW_IMAGE_SIZE`, the two large `__ro_after_init` image tables, and comments describing each image’s intended counter meanings. The arrays are indexed by image ID chosen in `perf_write()`.
- Dependencies: included only by `perf.c`; image sizes and ordering must match that driver’s CPU-interface selection and `MAX_*_IMAGES` expectations from other headers.
- Integration role: these tables are the trusted payloads written into RDRs/Runway state instead of accepting arbitrary user-provided hardware images, which reduces risk of hanging the CPU.
- Risks: opaque binary-like constants are hard to verify; correctness depends on exact correspondence with the RDR layout tables and write masks in `perf.c`; some comments explicitly limit images to 32-bit applications or shared-library cases.
- Study notes: the most useful information is in the comments above each image, not the constants themselves. For research, map an image comment to the driver’s selection logic rather than trying to decode the raw words first.
