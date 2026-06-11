## `sources/bpf-next/arch/m68k/math-emu/multi_arith.h`
Purpose: helper layer for m68k soft-float extended-precision emulation, specifically 64/96/128-bit unsigned mantissa normalize/add/sub/mul/div paths used by `fp_ext`. Key symbols are `fp_denormalize`, `fp_overnormalize`, `fp_addmant`, `fp_addcarry`, `fp_submant`, `fp_multiplymant`, `fp_dividemant`, `fp_putmant128`, plus inline asm macros wrapping `mulu.l`, `divu.l`, `addx/subx`, bitfield ops, and `fp_set_sr()` overflow/inexact signaling from `fp_emu.h`. Integration risk is high because correctness depends on m68k-specific carry semantics, exact shift ranges, and sticky-bit handling; study the `cnt` case splits, 680x0 bitfield instructions, and how `lowmant` carries rounding state into later FP exception/rounding logic.

## `sources/bpf-next/arch/m68k/mm/Makefile`
Purpose: build selection for m68k MM code. `init.o` is always built; `cache.o`/`fault.o` depend on `CONFIG_MMU`, Motorola and ColdFire MMUs share `kmap.o`/`memory.o` with backend-specific `motorola.o` or `mcfmmu.o`, while Sun-3 uses `sun3kmap.o`/`sun3mmu.o`; `hwtest.o` is reused by Motorola and Sun-3. Integration note: object selection is architecture-path sensitive, so wrong Kconfig combinations change MM backend behavior entirely.

## `sources/bpf-next/arch/m68k/mm/cache.c`
Purpose: implements instruction-cache flush helpers for user/kernel mappings across 68040/060, ColdFire, and older 68k. Important symbols are `virt_to_phys_slow()` using `plpar` or `ptestr/mmusr`, `flush_icache_user_range`, `flush_icache_range`, and `flush_icache_user_page`; dependencies include CPU feature macros, exception-table fixup syntax, `page_to_phys`, and `set_fc()`. Risk areas are CPU-specific translation faults, page-by-page physical push on 040/060, and ColdFire set-wrapping logic; study how address-space function codes are switched around user-range flushes.

## `sources/bpf-next/arch/m68k/mm/fault.c`
Purpose: main m68k page-fault path and signal delivery bridge. `send_fault_sig()` distinguishes user/kernel faults and tries `fixup_exception()` before oopsing; `do_page_fault()` resolves stack growth, VMA permission checks, `handle_mm_fault()`, retry/error handling, and populates `current->thread.{signo,code,faddr}`. Dependencies are generic MM fault APIs, perf software fault accounting, trap helpers, and `fault.h`; risk is mostly lock/unlock control-flow correctness and accurate mapping of `error_code` bits to `VM_WRITE`/access faults, so trace the `goto` exits carefully.

## `sources/bpf-next/arch/m68k/mm/fault.h`
Purpose: local declarations for fault handling entry points. It exposes `do_page_fault()` and `send_fault_sig()` against forward-declared `struct pt_regs`, keeping the arch fault path decoupled from consumers.

## `sources/bpf-next/arch/m68k/mm/hwtest.c`
Purpose: safe early probing of potentially absent MMIO registers by temporarily replacing the VBR and catching bus errors in inline asm. Exported helpers are `hwreg_present()` and `hwreg_write()`, both saving IRQ state, stack pointer, and VBR around a test access. Integration risk is early-boot/CPU-state sensitivity: this code assumes no normal exception table yet and depends on exact bus-error vector slot layout.

## `sources/bpf-next/arch/m68k/mm/init.c`
Purpose: common MM init glue across MMU and no-MMU builds. It sets DMA zone limits from `memblock_end_of_DRAM()`, provides trivial no-MMU `paging_init()`, conditionally frees initmem, chooses vector storage with `VECTORS`, and for Motorola MMU walks kernel PGD/PMD/PTE structures to register pointer tables via `init_pointer_table()`. Study note: this file mostly delegates backend-specific work; the important integration point is that `mem_init()` only initializes pointer-table bookkeeping, not full mapping policy.

## `sources/bpf-next/arch/m68k/mm/kmap.c`
Purpose: m68k `ioremap`/`iounmap`/cachemode implementation, split between 040/060 “normal vmalloc area” mode and 020/030 early-termination-descriptor mode with its own `iolist`. Important paths are `get_io_area`, `free_io_area`, `__ioremap`, `iounmap`, and `kernel_set_cachemode`; dependencies include page-table allocators, MMU cache flag macros, platform direct-map shortcuts (Amiga/VIRT/ColdFire), and global TLB flushes. Risks: manual area management leaks on partial failure, mixed PMD/PTE descriptor handling under `CONFIG_PGTABLE_LEVELS == 3`, and subtle cache-mode bit masking; study the alignment/padding via `IO_SIZE` first.

## `sources/bpf-next/arch/m68k/mm/mcfmmu.c`
Purpose: ColdFire-specific MMU boot/setup, TLB-miss fill, and context management. Key symbols are `paging_init()`, `cf_tlb_miss()`, `cf_bootmem_alloc()`, `cf_mmu_context_init()`, `steal_context()`, and the `protection_map[16]`; dependencies include ColdFire MMU register helpers (`mmu_read/write`), page-table walkers, memblock, and generic mm context hooks. Risk centers on manual hardware refill logic, ASID/context exhaustion, and PTE dirty/writeback adjustments on misses; study the `KMAPAREA()` shortcut and how MMUTR/MMUDR fields are derived from software PTE bits.

## `sources/bpf-next/arch/m68k/mm/memory.c`
Purpose: physical-address cache maintenance for m68k pages/ranges. It defines 040/060 primitives (`clear040`, `cleari040`, `push040`, `pushcl040`) and exports `cache_clear()` and `cache_push()` with separate ColdFire, 040/060, and 020/030 paths plus optional L2 flush callback. Main risk is preserving dirty data on partial-page boundaries, especially around the 68060 bug workaround and `CPUSH` vs `CINV` semantics; study comments because they explain why begin/end pages are treated specially.

## `sources/bpf-next/arch/m68k/mm/motorola.c`
Purpose: Motorola-MMU backend for page-table page cacheability, pointer-table suballocation, protection-map setup, and full paging initialization. Important symbols include `mmu_page_ctor/dtor`, `init_pointer_table`, `get_pointer_table`, `free_pointer_table`, `kernel_page_table`, `kernel_ptr_table`, `map_node`, `protection_map`, and `paging_init()`. Dependencies are memblock, ptdesc/pagetable constructors, cache/TLB helpers, memory-node arrays, and `module_fixup`; risk is high because it mutates live page-table page cacheability and packs multiple pointer tables into one page using `ptdesc` metadata, so study the `PD_MARKBITS` allocator and early-term descriptors on 020/030 first.

## `sources/bpf-next/arch/m68k/mm/sun3kmap.c`
Purpose: Sun-3-specific `ioremap` built on PMEG/segment mapping rather than generic page tables. Core helpers are `do_page_mapin`, `do_pmeg_mapin`, `sun3_ioremap`, `__ioremap`, `iounmap`, and `sun3_map_test`; dependencies include Sun-3 MMU routines (`sun3_put_pte`, `sun3_get_segmap`, `mmu_emu_map_pmeg`) and vmalloc area allocation. Risks are PMEG validity management and fault-trapping assembly in `sun3_map_test`; integration role is the Sun-3 replacement for generic m68k `kmap.c`.

## `sources/bpf-next/arch/m68k/mm/sun3mmu.c`
Purpose: Sun-3 MMU backend boot paging initialization and page-protection map definition. `paging_init()` allocates low-level page tables from memblock, maps physical memory from `PAGE_OFFSET`, then hands off to `mmu_emu_init()`; `protection_map[16]` defines Linux VMA flag to Sun-3 PTE permission mapping. Study note: this backend is intentionally simpler than Motorola/ColdFire because runtime demand mapping is delegated to the PMEG MMU emulator.

## `sources/bpf-next/arch/m68k/mvme147/Makefile`
Purpose: board build file for MVME147; it only builds `config.o`. Integration is straightforward and entirely board-selection driven.

## `sources/bpf-next/arch/m68k/mvme147/config.c`
Purpose: MVME147 board setup for bootinfo filtering, reset, IRQ/timer init, RTC platform device registration, and SCC console output. Important symbols are `mvme147_parse_bootinfo`, `config_mvme147`, `mvme147_platform_init`, timer IRQ/clocksource setup via PCC timer 1, and `mvme147_scc_write`; dependencies include board registers from `mvme147hw.h`, generic `mach_*` hooks, `m48t59` platform data, and low-level `in_8/out_8`. Risks are direct MMIO magic addresses/timing and non-returning reset path; study the timer preload math and SCC poll/write sequence.

## `sources/bpf-next/arch/m68k/mvme147/mvme147.h`
Purpose: local declaration surface for MVME147 console write support. It exports `mvme147_scc_write()` to other board/console code.

## `sources/bpf-next/arch/m68k/mvme16x/Makefile`
Purpose: board build file for MVME16x; only `config.o` is compiled. No extra logic beyond object selection.

## `sources/bpf-next/arch/m68k/mvme16x/config.c`
Purpose: MVME16x board configuration covering bootinfo parsing, board-ID/model reporting, hardware inventory, early console (`CONFIG_EARLY_PRINTK` CD2401 path), RTC registration, abort/timer IRQs, and clocksource. Important symbols are `config_mvme16x`, `mvme16x_cons_write`, `mvme16x_sched_init`, `mvme16x_abort_int`, and exported `mvme16x_config`; dependencies include VME board ID structures, many hardcoded PCC/CD2401 register offsets, `m48t59`, and `mach_*` callbacks. Risks: significant board-revision branching, direct vector-table patching in abort handling, and bare MMIO access without wrappers in places; study `brdno == 0x0162/0x0172` split first.

## `sources/bpf-next/arch/m68k/mvme16x/mvme16x.h`
Purpose: local header exposing early-console writer `mvme16x_cons_write()`. It is a small integration hook between board code and console code.

## `sources/bpf-next/arch/m68k/q40/Makefile`
Purpose: board build control for Q40; builds `config.o` and `q40ints.o`. Integration role is pairing machine setup with its IRQ controller implementation.

## `sources/bpf-next/arch/m68k/q40/config.c`
Purpose: Q40 machine setup, early SRAM debug console, RTC access, reboot/halt hooks, heartbeat, IRQ masking cleanup, and PATA/keyboard platform-device registration. Important symbols are `config_q40`, `q40_hwclk`, `q40_get_rtc_pll`, `q40_set_rtc_pll`, `q40_mem_console_write`, and `q40_platform_init`; dependencies include Q40 master/RTC macros and platform core. Risks are raw hardware access and the intentionally primitive “debug=mem” console path writing directly into SRAM.

## `sources/bpf-next/arch/m68k/q40/q40.h`
Purpose: shared declarations for Q40 IRQ/timer/beep functions implemented in `q40ints.c`. It ties board init to interrupt backend symbols.

## `sources/bpf-next/arch/m68k/q40/q40ints.c`
Purpose: Q40 interrupt controller, ISA interrupt demux, frame timer, and simple sound generation. Key symbols are `q40_init_IRQ`, `q40_irq_handler`, `q40_irq_enable/disable`, `q40_sched_init`, `q40_timer_int`, and `q40_mksound`; dependencies include `master_inb/outb`, autovector setup, and `do_IRQ()`. Risks are acknowledged in comments: IRQ source aliasing, reentrancy around handlers that re-enable interrupts, and partial masking of shared external IRQs; study the `disabled/mext_disabled/q40_state` logic carefully.

## `sources/bpf-next/arch/m68k/sun3/Makefile`
Purpose: Sun-3 directory build rules. Always-built objects are `sun3ints.o`, `sun3dvma.o`, `idprom.o`; `CONFIG_SUN3` additionally brings `config.o`, `mmu_emu.o`, `leds.o`, `dvma.o`, `intersil.o`, and `prom/`. Risk/study note: the split suggests some helpers are reused by Sun-3x while true Sun-3 MMU/PROM pieces are conditional.

## `sources/bpf-next/arch/m68k/sun3/config.c`
Purpose: early Sun-3 machine init, PROM/FPU enable, PMEG reservation, bootmem sizing, machine hook setup, timer init, and optional SCSI platform-device registration. Important symbols are `sun3_init`, `config_sun3`, `sun3_bootmem_alloc`, `sun3_sched_init`, and `sun3_platform_init`; dependencies include PROM vectors, control-register macros, IDPROM, intersil clock, and sun3 interrupt helpers. Risks: many hardcoded PMEG reservations and comments flagging suspicious memory accounting, so study memory_end/kernel subtraction behavior before trusting boot layout.

## `sources/bpf-next/arch/m68k/sun3/dvma.c`
Purpose: Sun-3 IOMMU page programming for DVMA bus addresses. `dvma_map_iommu()` maps kernel pages to bus virtual pages via `dvma_page()`, and `sun3_dvma_init()` clears the PTE cache. Integration role is low-level backend used by common Sun DVMA allocator; risk is stale `ptelist` tracking or assumptions about 120 entries and page indexing.

## `sources/bpf-next/arch/m68k/sun3/idprom.c`
Purpose: reads Sun IDPROM into RAM, validates checksum/format, identifies machine model, and exports `idprom`. Important symbols are `idprom_init`, `sun3_get_model`, `display_system_type`, and `calc_idprom_cksum`; dependencies include PROM services and `machines.h` model constants. Risk is fail-stop behavior on unknown format/checksum, making it foundational for platform identification.

## `sources/bpf-next/arch/m68k/sun3/intersil.c`
Purpose: RTC read/write implementation for Sun-3 using the Intersil clock chip. `sun3_hwclk()` stops the clock, copies between `struct rtc_time` and `struct intersil_dt`, then restarts it with IRQ-safe sequencing. Risk/study note: observe the year offset (`+68`) and that `tm_sec` is first loaded from `csec` then overwritten by `second`, which may merit a closer correctness check.

## `sources/bpf-next/arch/m68k/sun3/leds.c`
Purpose: writes Sun-3 front-panel LEDs via control-space access by temporarily switching DFC to `FC_CONTROL`. Integration role is tiny but used by interrupt heartbeat code; risk is only low-level register context misuse.

## `sources/bpf-next/arch/m68k/sun3/mmu_emu.c`
Purpose: software PMEG/segmap MMU emulator for Sun-3 demand mapping and context recycling. Important symbols are `mmu_emu_init`, `clear_context`, `get_free_context`, `mmu_emu_map_pmeg`, and `mmu_emu_handle_fault`, plus exported `m68k_vmalloc_end`; dependencies include PROM segmap accessors, page tables, DVMA init, and task `mm->context`. Risks are high: custom context allocator, PMEG ownership tracking, and fault-time synchronization with hardware state are all ad hoc; study the reserved-vs-dynamic `pmeg_alloc` states and kernel-context mirroring first.

## `sources/bpf-next/arch/m68k/sun3/prom/Makefile`
Purpose: build file for the Sun-3 PROM library. It builds `init.o`, `console.o`, `printf.o`, and `misc.o`; commented lines suggest prior bootstrapping/segment code no longer in use.

## `sources/bpf-next/arch/m68k/sun3/prom/console.c`
Purpose: PROM-backed console I/O wrappers. It provides nonblocking/blocking getchar/putchar helpers with IRQ save/restore around PROM vector calls; most device-type query code is compiled out. Integration role is support for early printing and PROM fallback services; risk is minimal beyond PROM behavior assumptions.

## `sources/bpf-next/arch/m68k/sun3/prom/init.c`
Purpose: minimal PROM library initialization. It stores the passed `linux_romvec *` in global `romvec`; note that `prom_vers`, revisions, and node pointers are declared but not initialized here, implying other code either ignores them or initializes elsewhere.

## `sources/bpf-next/arch/m68k/sun3/prom/misc.c`
Purpose: miscellaneous PROM calls: reboot, halt, IDPROM fetch, and version/revision accessors. `prom_halt()` intentionally loops forever around the PROM halt vector, and `prom_get_idprom()` reads control-space bytes after switching SFC. Risk is direct firmware dependency and permanent halt semantics.

## `sources/bpf-next/arch/m68k/sun3/prom/printf.c`
Purpose: tiny PROM `printf` used before normal consoles are up. It formats into `ppbuf` with optional KGDB packet mode, otherwise sends chars via `prom_putchar()` and inserts CR before LF. Study note: if `CONFIG_KGDB` and initialized, output semantics change from PROM console to remote packet transport.

## `sources/bpf-next/arch/m68k/sun3/sun3.h`
Purpose: local Sun-3 header collecting forward declarations for init, model/RTC/LED helpers, and MMU emulator entry points. Integration role is glue across Sun-3 and Sun-3x board code.

## `sources/bpf-next/arch/m68k/sun3/sun3dvma.c`
Purpose: common Sun-3/Sun-3x DVMA allocator and address-space manager over an IOMMU-backed bus aperture. Important symbols are `dvma_init`, `dvma_map_align`, `dvma_unmap`, `dvma_malloc_align`, and internal hole-cache management (`refill`, `rmcache`, `get_baddr`, `free_baddr`); dependencies include backend `dvma_map_iommu/unmap_iommu/map_cpu` and memblock. Risk areas are manual free-list coalescing, fixed-size hole cache, and `dvma_free()` being a stub, which is an obvious study target.

## `sources/bpf-next/arch/m68k/sun3/sun3ints.c`
Purpose: Sun-3 interrupt control, timer IRQ handling, and LED heartbeat. Key symbols are `sun3_enable_irq`, `sun3_disable_irq`, `sun3_init_IRQ`, `sun3_int5`, and `sun3_int7`; dependencies include intersil clock clear, `kstat_irqs_cpu`, and `sun3_leds()`. Risk is low, but note the timer handler manually toggles IRQ5 around `legacy_timer_tick()`.

## `sources/bpf-next/arch/m68k/sun3x/Makefile`
Purpose: Sun-3x build rules. It builds `config.o`, `time.o`, `dvma.o`, and `prom.o`, reusing some common Sun-3 pieces from sibling directories rather than its own interrupt/MMU stack.

## `sources/bpf-next/arch/m68k/sun3x/config.c`
Purpose: Sun-3x machine setup and machine-hook installation. It calls `sun3x_prom_init()`, wires scheduler/IRQ/reset/hwclk/model/hardware-list callbacks, and points `sun3_intreg` at the Sun-3x interrupt register; `sun3_leds()` is a no-op stub here. Study note: this file is intentionally thin, with most firmware/time behavior delegated elsewhere.

## `sources/bpf-next/arch/m68k/sun3x/dvma.c`
Purpose: Sun-3x IOMMU programming and CPU virtual mapping for DVMA pages. Important symbols are `dvma_map_cpu`, `dvma_map_iommu`, and `dvma_unmap_iommu`; dependencies include the common DVMA allocator, page-table allocators, and Sun-3x IOMMU register layout. Risks are direct IOMMU PTE programming without explicit locking and reliance on a simple linear index model.

## `sources/bpf-next/arch/m68k/sun3x/prom.c`
Purpose: Sun-3x PROM access/setup, halt/reboot handling, optional debug console, and a small compatibility shim for PROM-like functions. Important symbols are `sun3x_prom_init`, `sun3x_reboot`, `prom_halt`, `prom_get_idprom`, and early param `debug=prom`; dependencies include fixed firmware vector addresses and shared `idprom_init()`. Risk/study note: several PROM functions are stubbed (`prom_printf`, `prom_getbool`, `prom_getintdefault`), so callers must tolerate incomplete firmware service emulation.

## `sources/bpf-next/arch/m68k/sun3x/time.c`
Purpose: Sun-3x RTC access and minimal scheduler-clock start logic. `sun3x_hwclk()` talks to Mostek RTC registers in BCD, and `sun3x_sched_init()` simply pulses IRQ5 enable after disabling global interrupts; the more explicit timer IRQ handler is compiled out. Study note: timing support appears minimal and hardware-driven, so verify where periodic ticks are actually delivered.

## `sources/bpf-next/arch/m68k/sun3x/time.h`
Purpose: declarations for Sun-3x time support and the on-chip `struct mostek_dt` register layout. Integration role is shared between `config.c` and `time.c`.

## `sources/bpf-next/arch/m68k/tools/amiga/Makefile`
Purpose: host-side/toolchain-side build rules for the Amiga `dmesg` retrieval utility. It hardcodes `m68k-cbm-amigados-gcc`, `-noixemul`, and only builds target `dmesg`; risk is obvious portability/toolchain fragility.

## `sources/bpf-next/arch/m68k/tools/amiga/dmesg.c`
Purpose: standalone Amiga utility that scans Chip RAM for a `SAVEKMSG` structure and dumps kernel messages saved by `debug=mem`. Important pieces are the `savekmsg` layout and linear scan from `CHIPMEM_START` to configurable end. Risk/study note: this is raw physical-memory userland tooling, so it assumes privileged direct memory access and exact in-memory ABI.

## `sources/bpf-next/arch/m68k/virt/Makefile`
Purpose: build rules for the QEMU virtual m68k machine. It compiles `config.o`, `ints.o`, and `platform.o`.

## `sources/bpf-next/arch/m68k/virt/config.c`
Purpose: virtual-machine bootinfo parsing and machine-hook registration. `virt_parse_bootinfo()` decodes QEMU version and MMIO/IRQ tuples for PIC/RTC/TTY/control/virtio, `virt_sched_init()` starts the goldfish timer, and `config_virt()` sets up earlycon and core machine hooks. Risk is mostly ABI coupling to bootinfo record tags/layout.

## `sources/bpf-next/arch/m68k/virt/ints.c`
Purpose: interrupt controller backend for the QEMU/goldfish virtual machine. Important symbols are `virt_init_IRQ`, `goldfish_pic_irq`, `virt_irq_enable/disable/startup`, and `virt_nmi_handler`; dependencies include bootinfo-provided MMIO bases, chained IRQ handlers, and resource reservation of PIC windows. Study note: IRQ numbering is remapped from `IRQ_USER` in 32-source PIC blocks, so understanding `GF_PIC/GF_IRQ` is key.

## `sources/bpf-next/arch/m68k/virt/platform.c`
Purpose: registers virtual-machine platform devices for goldfish TTY/RTC, QEMU control, and up to 128 `virtio-mmio` devices. `virt_platform_init()` also forces `min_low_pfn = 0` so goldfish-tty gets DMA-able memory. Risk is low, but it is tightly coupled to the boot ABI and fixed resource strides (`0x200` per virtio device).

## `sources/bpf-next/arch/microblaze/Kbuild`
Purpose: top-level MicroBlaze arch subdir composition. It always includes `kernel/`, `mm/`, `boot/dts/`, adds `pci/` when `CONFIG_PCI`, and marks `boot` as a cleanable subdir. Integration role is purely build graph assembly.

## `sources/bpf-next/arch/microblaze/Kconfig`
Purpose: main MicroBlaze architecture Kconfig, defining the arch symbol, feature selects, endian choice, boot defaults, MMU/highmem layout knobs, reset vector/kernel base/task size overrides, and optional MicroBlaze manager support. Key integration knobs are `CPU_BIG_ENDIAN`/`CPU_LITTLE_ENDIAN`, forced `MMU=y`, `CMDLINE*`, `HIGHMEM`, `LOWMEM_SIZE`, `KERNEL_START`, and `TASK_SIZE`. Risk/study note: many “advanced” layout options directly affect ABI/virtual address assumptions used later in `page.h`, `pgtable.h`, and boot image rules.

## `sources/bpf-next/arch/microblaze/Kconfig.debug`
Purpose: placeholder debug Kconfig file. It currently contains only the SPDX header, so no architecture-specific debug options are exposed here.

## `sources/bpf-next/arch/microblaze/Makefile`
Purpose: MicroBlaze arch build logic, especially CPU feature flag derivation and image targets. It computes `CPU_MAJOR/MINOR/REV` from `CONFIG_XILINX_MICROBLAZE0_HW_VER`, sets HW mul/div/barrel/pcmp compiler flags, configures endianness flags, reserves `r31` for `current`, and defines `linux.bin`, `linux.bin.gz`, `linux.bin.ub`, and `simpleImage.<dt>` targets. Risks are build-time ABI sensitivity to Kconfig CPU features and embedded DTB target naming; study the interaction between `CONFIG_KERNEL_START`, `DTB`, and boot image recipes.

## `sources/bpf-next/arch/microblaze/boot/Makefile`
Purpose: boot-image generation rules. It objcopies `vmlinux` to `linux.bin`, optionally wraps with U-Boot headers or gzip, and creates `simpleImage.<DTB>` variants with strip/copy helpers; `UIMAGE_LOADADDR` comes from `CONFIG_KERNEL_BASE_ADDR`. Integration role is final artifact packaging for bootloaders.

## `sources/bpf-next/arch/microblaze/boot/dts/Makefile`
Purpose: DTB build/selection logic for MicroBlaze boot images. It defaults to `system.dtb`, optionally builds `linked_dtb.o`, copies a selected `$(DTB).dtb` into `system.dtb`, and sets `DTC_FLAGS := -p 1024`. Study note: the copy rule means the linked assembly always consumes `system.dtb`, regardless of original DTS name.

## `sources/bpf-next/arch/microblaze/boot/dts/linked_dtb.S`
Purpose: embeds `arch/microblaze/boot/dts/system.dtb` into the `__fdt_blob` section via `.incbin`. This is the binary-ABI point that makes `simpleImage.<dt>` self-contained.

## `sources/bpf-next/arch/microblaze/include/asm/Kbuild`
Purpose: header generation/export metadata for MicroBlaze asm headers. It requests generated `syscall_table.h` and aliases many asm headers to generic implementations (`cmpxchg.h`, `extable.h`, `tlb.h`, etc.). Integration role: controls exported UAPI/kernel header surface.

## `sources/bpf-next/arch/microblaze/include/asm/asm-compat.h`
Purpose: C/assembly portability macros for constant/stringification handling. Important symbols are `stringify_in_c(...)` and `ASM_CONST(x)` with different definitions under `__ASSEMBLER__`.

## `sources/bpf-next/arch/microblaze/include/asm/asm-offsets.h`
Purpose: thin include wrapper exposing generated asm offsets. Integration note: consumers rely on the build-generated `generated/asm-offsets.h`.

## `sources/bpf-next/arch/microblaze/include/asm/barrier.h`
Purpose: defines `mb()` as `mbar 1` and then includes generic barrier helpers. It is the arch memory-ordering primitive.

## `sources/bpf-next/arch/microblaze/include/asm/cache.h`
Purpose: cacheline and alignment constants. It sets `L1_CACHE_SHIFT/BYTES`, `SMP_CACHE_BYTES`, and minimum DMA/SLAB alignment to cacheline size; dependencies are only `registers.h`.

## `sources/bpf-next/arch/microblaze/include/asm/cacheflush.h`
Purpose: MicroBlaze cache API surface over function pointers in global `mbc`. It provides icache/dcache enable/flush/invalidate macros, `flush_dcache_page/folio`, `flush_cache_page`, and executable-page `copy_to_user_page()` synchronization. Risk/study note: comments state D-cache is write-through, but some callers still use flush/invalidate hooks for JFFS2 and exec correctness.

## `sources/bpf-next/arch/microblaze/include/asm/checksum.h`
Purpose: arch override for TCP/UDP pseudo-header checksum accumulation. `csum_tcpudp_nofold()` uses inline asm `add/addc`; endian-specific packing changes the `len+proto` contribution under `__MICROBLAZEEL__`.

## `sources/bpf-next/arch/microblaze/include/asm/cpuinfo.h`
Purpose: structures and helpers describing MicroBlaze CPU/PVR/cache/family capabilities. Key pieces are `struct cpuinfo`, lookup-table declarations, global `cpuinfo`, setup entry points, and helper `fcpu()` for DT property reads. Integration role is arch capability discovery from DT/PVR.

## `sources/bpf-next/arch/microblaze/include/asm/current.h`
Purpose: reserves register `r31` for the current task pointer. It defines `CURRENT_TASK`, declares `register struct task_struct *current asm("r31");`, and aliases `get_current()` to that register variable; build flags must match this contract.

## `sources/bpf-next/arch/microblaze/include/asm/delay.h`
Purpose: busy-wait delay primitives. `__delay()` is a simple decrement loop; `__udelay()` scales microseconds using `loops_per_jiffy`, and `udelay/ndelay` add compile-time bounds checking via undefined `__bad_*delay()` traps. Risk is arithmetic assumptions around `HZ` and `loops_per_jiffy`, documented in detail.

## `sources/bpf-next/arch/microblaze/include/asm/dma.h`
Purpose: defines `MAX_DMA_ADDRESS` as `CONFIG_KERNEL_START + memory_size - 1`. Integration role is small but important for DMA API bounds.

## `sources/bpf-next/arch/microblaze/include/asm/elf.h`
Purpose: MicroBlaze ELF personality wiring. Most register-set macros are placeholders guarded by `__uClinux__`; the concrete behavior here is `SET_PERSONALITY(ex)` forcing `PER_LINUX_32BIT`. Study note: this header is intentionally sparse and leans on `uapi/asm/elf.h`.

## `sources/bpf-next/arch/microblaze/include/asm/entry.h`
Purpose: declarations used by low-level exception/syscall entry code. It exposes per-CPU entry variables (`KSP`, `KM`, `ENTRY_SP`, `R11_SAVE`, `CURRENT_SAVE`) and `do_notify_resume()`. Integration role: assembly/C handshake for trap entry.

## `sources/bpf-next/arch/microblaze/include/asm/exceptions.h`
Purpose: MicroBlaze exception-control macros and handler prototypes. It defines `HWEX_MSR_BIT`, arch-specific enable/disable sequences depending on `CONFIG_XILINX_MICROBLAZE0_USE_MSR_INSTR`, and declares `full_exception`, `sw_exception`, `bad_page_fault`, `die`, and `_exception`. Risk is direct MSR manipulation and instruction-sequence dependence.

## `sources/bpf-next/arch/microblaze/include/asm/fixmap.h`
Purpose: compile-time fixed virtual-address definitions, especially highmem `kmap` slots. Key symbols are `FIXADDR_TOP`, enum `fixed_addresses`, `__set_fixmap()`, `FIXADDR_START`, and `FIXMAP_PAGE_NOCACHE`; dependencies include `CONFIG_HIGHMEM` and generic fixmap helpers.

## `sources/bpf-next/arch/microblaze/include/asm/flat.h`
Purpose: relocation helpers for uClinux flat binaries on MicroBlaze, where some 32-bit addresses are split across `imm` + use instruction pairs. `flat_get_addr_from_rp()` and `flat_put_addr_at_rp()` decode/encode either split or direct references based on the high bit of `relval`. ABI relevance is high for flat-loader correctness.

## `sources/bpf-next/arch/microblaze/include/asm/ftrace.h`
Purpose: MicroBlaze ftrace interface definitions. It sets `MCOUNT_ADDR`, `MCOUNT_INSN_SIZE`, declares `_mcount`, `ftrace_call_graph`, `prepare_ftrace_return`, and leaves `dyn_arch_ftrace` empty; `ftrace_call_adjust()` is identity because relocation site equals call address.

## `sources/bpf-next/arch/microblaze/include/asm/futex.h`
Purpose: futex atomic operations implemented with MicroBlaze load-linked/store-conditional style instructions (`lwx`/`swx`) plus exception tables. Important APIs are `arch_futex_atomic_op_inuser()` and `futex_atomic_cmpxchg_inatomic()`. Risk is correctness under user faults and limited op coverage (`SET/ADD/OR/ANDN/XOR` only); study the inline asm retry/fixup flow.

## `sources/bpf-next/arch/microblaze/include/asm/hash.h`
Purpose: software fallback for `__hash_32()` when no hardware multiplier exists. It either uses a barrel-shifter-optimized constant multiply by `GOLDEN_RATIO_32` or a much longer add/shift chain without barrel shifting. Integration role is arch hash primitive selection based on CPU config.

## `sources/bpf-next/arch/microblaze/include/asm/highmem.h`
Purpose: highmem temporary/permanent mapping layout for MicroBlaze. It defines PKMAP sizing/base macros, `flush_cache_kmaps()`, and local TLB flush hooks after kmap map/unmap. Dependencies are `fixmap.h`, `PAGE_SIZE`, and highmem config.

## `sources/bpf-next/arch/microblaze/include/asm/io.h`
Purpose: IO mapping and endian-aware MMIO access API. Important pieces are `_IO_BASE/_ISA_MEM_BASE`, `ioremap/iounmap` declarations, `out_be*/in_be*`, `out_le*/in_le*`, and byte ops `out_8/in_8`; PCI-specific bases exist only under `CONFIG_PCI`. Integration role is foundational for device drivers and platform code.

## `sources/bpf-next/arch/microblaze/include/asm/irq.h`
Purpose: small IRQ header that pulls in generic IRQ definitions and declares `do_IRQ(struct pt_regs *regs)`. It is the assembly/C interrupt entry bridge.

## `sources/bpf-next/arch/microblaze/include/asm/irqflags.h`
Purpose: local IRQ save/restore/enable/disable primitives, with alternate implementations depending on whether MSR set/clear instructions exist. Risk/study note: comments already flag a potential concern about using `r0` implicitly in some asm forms; otherwise this is the core interrupt-state ABI.

## `sources/bpf-next/arch/microblaze/include/asm/kgdb.h`
Purpose: KGDB architecture support constants and breakpoint helper. It defines `NUMREGBYTES`, `BREAK_INSTR_SIZE`, `CACHE_FLUSH_IS_SAFE`, inline `arch_kgdb_breakpoint()` using `brki r16, 0x18`, and prototype `microblaze_kgdb_break()`.

## `sources/bpf-next/arch/microblaze/include/asm/mmu.h`
Purpose: low-level MicroBlaze MMU/TLB structure and bitfield definitions plus context type. It defines hardware `PTE` and `SEGREG` layouts, PP permission encodings, TLB entry masks/fields, `_tlbie/_tlbia`, and constants like `MICROBLAZE_TLB_SIZE` and `MICROBLAZE_LMB_TLB_ID`. ABI/tooling relevance is high because these bit definitions drive fault handlers and page-table encoding elsewhere.

## `sources/bpf-next/arch/microblaze/include/asm/mmu_context.h`
Purpose: wrapper header selecting `asm/mmu_context_mm.h`. It exists to keep inclusion paths stable.

## `sources/bpf-next/arch/microblaze/include/asm/mmu_context_mm.h`
Purpose: MicroBlaze MMU context allocator/switch logic. Important symbols are `CTX_TO_VSID`, `NO_CONTEXT/FIRST_CONTEXT/LAST_CONTEXT`, globals `context_map`, `next_mmu_context`, `nr_free_contexts`, `context_mm`, and inline `get_mmu_context`, `destroy_context`, `switch_mm`, `activate_mm`; dependency is `set_context()`. Risk centers on context stealing and bitmap management, but the code is conventional for small-ASID systems.

## `sources/bpf-next/arch/microblaze/include/asm/module.h`
Purpose: module ABI definitions for MicroBlaze relocations. It enumerates `R_MICROBLAZE_*` relocation types and defines a simple `module_t`; this is binary-tooling relevant for module loader/linker support.

## `sources/bpf-next/arch/microblaze/include/asm/page.h`
Purpose: core page/address translation definitions for MMU MicroBlaze. It defines `LOAD_OFFSET`, `PAGE_OFFSET`, `pte_t/pgd_t/pgprot_t`, physical/virtual conversion macros `__pa/__va`, PFN helpers, memory globals, and ties kernel virtual mapping to `CONFIG_KERNEL_START`/`CONFIG_KERNEL_BASE_ADDR`. Risk/study note: many later headers assume these address formulas exactly, so advanced Kconfig layout changes propagate here.

## `sources/bpf-next/arch/microblaze/include/asm/pci-bridge.h`
Purpose: declares MicroBlaze PCI host-bridge abstraction `struct pci_controller` and related helpers. Under `CONFIG_PCI` it exports `hose_list` and `pcibios_vaddr_is_ioport()`, otherwise stubs to false. Integration role is modest because the struct currently models only one IO resource.

## `sources/bpf-next/arch/microblaze/include/asm/pci.h`
Purpose: MicroBlaze PCI arch hooks. It defines min IO/MEM windows, says bus renumbering is off, declares `pci_domain_nr`/`pci_proc_domain`, advertises `HAVE_PCI_MMAP`, and provides a no-op `xilinx_pci_init()`. Mostly policy/config surface rather than implementation.

## `sources/bpf-next/arch/microblaze/include/asm/pgalloc.h`
Purpose: page-table allocation API glue. It declares `pte_alloc_one_kernel`, `__bad_pte`, sets `pgd_alloc(mm)` to `__pgd_alloc(mm, 0)`, and defines `pmd_populate*` as direct physical/virtual pointer stores. Integration role is the arch-specific piece above generic pgalloc.

## `sources/bpf-next/arch/microblaze/include/asm/pgtable.h`
Purpose: main Linux-style page-table and PTE bit definitions for MicroBlaze. Important content includes `VMALLOC_START/END`, MicroBlaze-specific `_PAGE_*` software/hardware bit mapping, page protection constants (`PAGE_*`), PTE accessors/modifiers, atomic `pte_update`, swap encoding with `_PAGE_SWP_EXCLUSIVE`, and declarations for `do_page_fault`, `map_page`, `mmu_init`, and memory setup globals. Risk is high because the header documents subtle overloading of hardware TLB bits into Linux PTE semantics; study the comment block on bit assignments before touching any permission or swap logic.

## `sources/bpf-next/arch/microblaze/include/asm/processor.h`
Purpose: task/thread/process ABI definitions. It sets `TASK_SIZE = CONFIG_KERNEL_START`, `TASK_UNMAPPED_BASE`, defines `struct thread_struct`, `INIT_THREAD`, task stack/register helpers, and kernel stack sizing; dependencies include `current.h` and entry/ptrace layout. Integration role is process context and user/kernel VA split policy.

## `sources/bpf-next/arch/microblaze/include/asm/ptrace.h`
Purpose: simple ptrace helper header over UAPI register layout. It defines `kernel_mode`, `user_mode`, IP/SP accessors, and `regs_return_value()` as `r3`. This is part of syscall/exception ABI interpretation.

## `sources/bpf-next/arch/microblaze/include/asm/pvr.h`
Purpose: Processor Version Register definitions and decoding macros. It defines the 12-word `struct pvr_s`, many `PVR*` bit masks, convenience macros for cache/MMU/FPU/family properties, and `cpu_has_pvr()`/`get_pvr()`. Study note: this is the canonical source for mapping hardware synthesis options into runtime capability flags.

## `sources/bpf-next/arch/microblaze/include/asm/registers.h`
Purpose: symbolic definitions for MSR/FSR/ESR bits. It includes interrupt, cache, exception, user/virtual mode, and zone/store fault bits used throughout entry, exception, and MMU code.

## `sources/bpf-next/arch/microblaze/include/asm/seccomp.h`
Purpose: seccomp arch glue. It maps `__NR_seccomp_sigreturn` to `__NR_sigreturn` and otherwise defers to generic seccomp definitions.

## `sources/bpf-next/arch/microblaze/include/asm/sections.h`
Purpose: section-symbol declarations. It exposes `_ssbss/_esbss`, interrupt vector table bounds, and embedded FDT section symbols `_fdt_start/_fdt_end`, which matter for boot/image code.

## `sources/bpf-next/arch/microblaze/include/asm/setup.h`
Purpose: machine setup declarations. It exports `cmd_line`, `klimit`, `mmu_reset()`, `machine_early_init()`, and restart/shutdown/poweroff hooks. Integration role is early boot and platform control surface.

## `sources/bpf-next/arch/microblaze/include/asm/string.h`
Purpose: optional optimized string routine declarations when `CONFIG_OPT_LIB_FUNCTION` is enabled. It marks `memset`, `memcpy`, and `memmove` as arch-provided.

## `sources/bpf-next/arch/microblaze/include/asm/switch_to.h`
Purpose: task context-switch hook. It declares `_switch_to()` and defines the `switch_to(prev, next, last)` macro around thread_info pointers. This is a narrow but essential scheduler ABI point.

## `sources/bpf-next/arch/microblaze/include/asm/syscall.h`
Purpose: syscall register ABI helpers for tracing/audit/seccomp. It defines syscall number source `r12`, return/error in `r3`, argument extraction from `r5`-`r10`, and declares `do_syscall_trace_enter/leave`; `syscall_get_arch()` returns `AUDIT_ARCH_MICROBLAZE`. Study note: the explicit arg-switch helper is the key place to confirm calling convention.

## `sources/bpf-next/arch/microblaze/include/asm/thread_info.h`
Purpose: per-thread low-level state and flag definitions. It sets 8 KiB thread stack sizing, defines `struct cpu_context` and `struct thread_info`, provides `current_thread_info()`, and enumerates `TIF_*`/`_TIF_*` work flags for syscall return and signal/resched handling. Integration role is entry.S/scheduler contract.

## `sources/bpf-next/arch/microblaze/include/asm/timex.h`
Purpose: arch timing constant header. It includes generic `timex.h` and sets `CLOCK_TICK_RATE` to 1000.

## `sources/bpf-next/arch/microblaze/include/asm/tlbflush.h`
Purpose: MicroBlaze TLB flush API wrappers over `_tlbie/_tlbia`. It defines local/global flush helpers, empty `flush_tlb_kernel_range`, no-op `update_mmu_cache_range`, and trivial `flush_tlb_pgtables`. Study note: this architecture largely falls back to whole-TLB invalidation.

## `sources/bpf-next/arch/microblaze/include/asm/uaccess.h`
Purpose: user-copy/access primitives for MicroBlaze. Important pieces are `__copy_tofrom_user`, `clear_user`, `get_user`/`put_user` inline asm with exception tables, raw copy helpers, and `strncpy_from_user`/`strnlen_user` declarations. Risks are the hand-written fault-fixup asm and 8-byte special cases; this is a key ABI/security study area.


