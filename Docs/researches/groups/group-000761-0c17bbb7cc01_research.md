## `sources/bpf-next/arch/m68k/include/asm/mcf_pgtable.h`
Purpose: ColdFire MMU/PTE encoding and inline page-table helpers. Key symbols: `CF_PAGE_*`, `CF_PAGE_MMUTR/MMUDR_*`, `PAGE_*`, swap-entry encoding, `pte_*` mutators, folded `pmd`; depends on `mcfmmu.h` and `page.h`. Integration/risk/study: this is the ColdFire-specific backend selected by `pgtable_mm.h`; fake dirty/accessed bits are software-only and must be masked before hardware programming.

## `sources/bpf-next/arch/m68k/include/asm/mcfclk.h`
Purpose: minimal ColdFire clock object ABI. Key symbols: `struct clk_ops`, `struct clk`, `DEFINE_CLK`, `__clk_init_enabled/disabled`; config split on `MCFPM_PPMCR0/1`. Integration/risk/study: platform code instantiates static clock descriptors with bank/slot metadata; macro signature changes across configs, so callers are configuration-sensitive.

## `sources/bpf-next/arch/m68k/include/asm/mcfdma.h`
Purpose: register offsets and bitfields for ColdFire on-chip DMA engines. Key symbols: `MCFDMA_*` register offsets plus separate layouts for `!CONFIG_M5272` and `CONFIG_M5272`. Integration/risk/study: driver code uses this as pure hardware description; the two DMA variants are materially different, so wrong config selection would misprogram registers.

## `sources/bpf-next/arch/m68k/include/asm/mcfgpio.h`
Purpose: generic ColdFire GPIO facade plus SoC-specific port/register mapping. Key symbols: fallback `__gpio_*` wrappers when `!CONFIG_GPIOLIB`, port width selection by `CONFIG_M52xx/...`, helpers `__mcfgpio_ppdr/podr/pddr`. Integration/risk/study: relies on many CPU-specific register macros from SIM/GPIO headers; the integration role is to normalize very different GPIO blocks, but correctness depends heavily on the selected SoC config and `MCFGPIO_PIN_MAX`.

## `sources/bpf-next/arch/m68k/include/asm/mcfintc.h`
Purpose: constants and helpers for the simple ColdFire interrupt controller. Key symbols: `MCFSIM_ICR_*`, `MCFINTC_*` IMR bit positions, `mcf_irq2imr[]`, `mcf_mapirq2imr()`, `mcf_setimr()/clrimr()`. Integration/risk/study: board/CPU init code must build the IRQ-to-IMR mapping because IRQ numbers do not map 1:1 to mask bits.

## `sources/bpf-next/arch/m68k/include/asm/mcfmmu.h`
Purpose: ColdFire v4e MMU register map, bit definitions, and raw accessors. Key symbols: fixed `MMUBASE`, `MMUCR/MMUOR/MMUSR/MMUAR/MMUTR/MMUDR`, `mmu_read()/mmu_write()`, early MMU/TLB externs. Integration/risk/study: this is the hardware contract consumed by ColdFire paging/TLB code; `mmu_write()` inserts a `nop`, suggesting ordering sensitivity.

## `sources/bpf-next/arch/m68k/include/asm/mcfpit.h`
Purpose: PIT timer register offsets and control bits. Key symbols: `MCFPIT_PCSR/PMR/PCNTR`, `MCFPIT_PCSR_*`. Integration/risk/study: pure hardware-definition header for PIT-based timer drivers; clock-divider and enable bits are the main study points.

## `sources/bpf-next/arch/m68k/include/asm/mcfqspi.h`
Purpose: platform-data ABI for the ColdFire QSPI driver. Key symbols: `struct mcfqspi_cs_control`, `struct mcfqspi_platform_data`. Integration/risk/study: driver expects software-controlled chip select rather than using the four hardware CS lines; `select`/`deselect` are required callbacks.

## `sources/bpf-next/arch/m68k/include/asm/mcfsim.h`
Purpose: top-level selector for CPU-specific ColdFire SIM headers. Key symbols: `#include <asm/m52xxsim.h>` family plus optional `mcfintc.h`. Integration/risk/study: central compile-time dispatch point; many later headers depend on SIM register macros coming from here.

## `sources/bpf-next/arch/m68k/include/asm/mcfslt.h`
Purpose: register/bit definitions for the ColdFire Slice Timer. Key symbols: `MCFSLT_*`, `MCFSLT_SCR_*`, `MCFSLT_SSR_*`. Integration/risk/study: pure MMIO description for timer code.

## `sources/bpf-next/arch/m68k/include/asm/mcftimer.h`
Purpose: register and bit definitions for the generic ColdFire timer block. Key symbols: `MCFTIMER_*`, `MCFTIMER_TMR_*`, `MCFTIMER_TER_*`; `TER` offset varies for `CONFIG_M53xx/M5441x`. Integration/risk/study: used by timer/clockevent drivers; offset differences make config selection important.

## `sources/bpf-next/arch/m68k/include/asm/mcfuart.h`
Purpose: ColdFire UART hardware description and platform data. Key symbols: `struct mcf_platform_uart`, register offsets, MR/USR/UCSR/UCR/UIR bitfields, FIFO size selection. Integration/risk/study: serial driver backends consume this directly; some registers and FIFO behavior are model-specific (`CONFIG_M5272`, `CONFIG_M54xx`).

## `sources/bpf-next/arch/m68k/include/asm/mcfwdebug.h`
Purpose: ColdFire debug module register definitions and a `wdebug()` inline emitter. Key symbols: `MCFDEBUG_*` registers/bitfields, `wdebug(int reg, unsigned long data)`. Integration/risk/study: header embeds instruction construction/alignment logic and inline assembly, so ABI/layout correctness matters more than algorithmic behavior.

## `sources/bpf-next/arch/m68k/include/asm/mmu.h`
Purpose: define `mm_context_t` for MMU kernels, else defer to generic nommu. Integration/risk/study: tiny type-selection shim used by context-management code.

## `sources/bpf-next/arch/m68k/include/asm/mmu_context.h`
Purpose: architecture-specific MMU context switching across ColdFire, Sun3, and classic Motorola MMUs. Key symbols: ColdFire ASID allocator (`NO_CONTEXT`, `context_map`, `get_mmu_context()`, `load_ksp_mmu()`), Sun3 context hooks, 020/030 vs 040/060 switch paths. Integration/risk/study: this is central scheduler/MM glue; ColdFire manually walks page tables and inserts a TLB entry for the kernel stack, so page-table semantics and TLB programming must stay aligned with `mcf_pgtable.h/mcfmmu.h`.

## `sources/bpf-next/arch/m68k/include/asm/module.h`
Purpose: m68k module-loader arch metadata and fixup section support. Key symbols: `enum m68k_fixup_type`, `struct m68k_fixup_info`, `MODULE_ARCH_INIT`, `m68k_fixup()` asm macro, `module_fixup()`. Integration/risk/study: MMU kernels record relocation-like fixups into a dedicated section for runtime patching of arch constants.

## `sources/bpf-next/arch/m68k/include/asm/module.lds.h`
Purpose: linker script fragment defining `.m68k_fixup` boundaries. Integration/risk/study: consumed by module linking so `__start_fixup/__stop_fixup` can delimit fixup records.

## `sources/bpf-next/arch/m68k/include/asm/motorola_pgalloc.h`
Purpose: page-table allocation wrappers for classic Motorola MMUs. Key symbols: `get_pointer_table()/free_pointer_table()`, `pte/pmd/pgd_*` alloc/free/populate helpers. Integration/risk/study: almost all logic is delegated; this file mainly adapts generic MM expectations to the arch allocator ABI.

## `sources/bpf-next/arch/m68k/include/asm/motorola_pgtable.h`
Purpose: descriptor encoding and PTE/PMD/PUD helpers for non-ColdFire, non-Sun3 MMUs. Key symbols: `_PAGE_*`, `_TABLE_MASK`, cache-mode globals, `PAGE_*`, `pmd_set()/pud_set()`, swap encoding. Integration/risk/study: selected by `pgtable_mm.h`; cache-mode behavior depends on CPU family and values initialized in `head.S`, so this header is tightly coupled to early boot.

## `sources/bpf-next/arch/m68k/include/asm/movs.h`
Purpose: inline assembly macros for control-space `movec/movs` operations. Key symbols: `SET/GET_{DFC,SFC,VBR}`, `SET/GET_CONTROL_{BYTE,WORD}`. Integration/risk/study: used by Sun3/custom-MMU code and any code needing alternate function-code access; pure ISA helper layer.

## `sources/bpf-next/arch/m68k/include/asm/mvme147hw.h`
Purpose: MVME147 board hardware map and PCC register layout. Key symbols: `struct pcc_regs`, `m147_pcc`, PCC IRQ constants, SCC/LANCE base addresses. Integration/risk/study: board drivers and early platform code use these fixed MMIO/IRQ definitions directly.

## `sources/bpf-next/arch/m68k/include/asm/mvme16xhw.h`
Purpose: MVME16x board hardware map, IRQ assignments, and config bits. Key symbols: `MVMElp`, base addresses, `MVME16x_IRQ_*`, `mvme16x_config` feature flags. Integration/risk/study: board support code reads these macros to select peripherals and decode board capabilities.

## `sources/bpf-next/arch/m68k/include/asm/natfeat.h`
Purpose: ARAnyM Native Features API surface. Key symbols: `nf_get_id()`, `nf_call()`, `nf_init()/nf_shutdown()`, `nfprint()`. Integration/risk/study: simple ABI declaration header; varargs and `long`-sized calling convention make host/guest ABI assumptions important.

## `sources/bpf-next/arch/m68k/include/asm/nettel.h`
Purpose: NETtel/CLEOPATRA board-specific GPIO/LED helpers. Key symbols: DTR/DCD bit macros, `NETtel_LEDADDR`, inline `mcf_getppdata()/mcf_setppdata()` split by CPU family. Integration/risk/study: board serial/modem support uses this to abstract PPIO wiring; functionality is highly board/model specific.

## `sources/bpf-next/arch/m68k/include/asm/nubus.h`
Purpose: Nubus I/O accessor and remap helpers for m68k Macs. Key symbols: `nubus_read*/write*`, memcpy/memset helpers, `nubus_remap_*`. Integration/risk/study: thin mapping onto raw I/O and `__ioremap`; mainly an API-compatibility header for Nubus drivers.

## `sources/bpf-next/arch/m68k/include/asm/openprom.h`
Purpose: PROM/OpenBoot ABI structs and constants, reused under m68k Sun3/Sun3x. Key symbols: `linux_romvec`, `linux_nodeops`, bootarg/memory/device structs, PROM node/register/range layouts. Integration/risk/study: structure layout is ABI-critical and large; naming still reflects SPARC heritage, but the integration role here is firmware interoperability.

## `sources/bpf-next/arch/m68k/include/asm/oplib.h`
Purpose: C API for PROM library operations. Key symbols: global firmware state (`romvec`, `prom_vers`, `prom_root_node`) and dozens of `prom_*` helpers for I/O, device tree, memory, SMP, console. Integration/risk/study: higher-level firmware-facing code should use this rather than raw `linux_romvec` callbacks.

## `sources/bpf-next/arch/m68k/include/asm/page.h`
Purpose: core page-type definitions and RAM globals. Key symbols: `pte_t/pmd_t/pgd_t/pgprot_t`, `pgtable_t`, `pte_val()/__pte()`, `_rambase/_ramstart/_ramend`; includes MMU or NOMMU page backend. Integration/risk/study: foundational type header shared by all paging code.

## `sources/bpf-next/arch/m68k/include/asm/page_mm.h`
Purpose: MMU-kernel page helpers, cache-aware clear/copy, and physical/virtual conversion. Key symbols: optimized `copy_page()/clear_page()` for 040/060, `__pa/__va`, `virt_to_pfn()/pfn_to_virt()`, `m68k_fixup()`-based relocation. Integration/risk/study: ties runtime memory offset fixups to module fixup machinery; address conversion behavior differs sharply for Sun3 vs other MMU systems.

## `sources/bpf-next/arch/m68k/include/asm/page_no.h`
Purpose: NOMMU page helpers and trivial address conversions. Key symbols: identity `__pa/__va`, simple `virt_to_page/page_to_virt`, `memory_start/end`. Integration/risk/study: minimal backend for uClinux-style builds; many VM concepts are intentionally degenerate.

## `sources/bpf-next/arch/m68k/include/asm/page_offset.h`
Purpose: compute `PAGE_OFFSET_RAW` from config/machine family. Integration/risk/study: tiny but important compile-time constant source used by `page.h` and address-conversion logic.

## `sources/bpf-next/arch/m68k/include/asm/parport.h`
Purpose: m68k-specific hooks for `parport_pc.c`. Key symbols: `insl/outsl` remaps, `parport_pc_find_nonpci_ports()`, Q40 gating via `MACH_IS_Q40`. Integration/risk/study: intentionally narrow header; no DMA or IRQ autoprobing support.

## `sources/bpf-next/arch/m68k/include/asm/pci.h`
Purpose: minimal PCI policy constants. Key symbols: `pcibios_assign_all_busses()`, `PCIBIOS_MIN_IO`, `PCIBIOS_MIN_MEM`. Integration/risk/study: architecture-level defaults for generic PCI code.

## `sources/bpf-next/arch/m68k/include/asm/pgalloc.h`
Purpose: top-level page-table allocator selector. Key symbols: includes `mcf_pgalloc.h`, `sun3_pgalloc.h`, or `motorola_pgalloc.h` under `CONFIG_MMU`; declares `m68k_setup_node()`. Integration/risk/study: compile-time dispatch only.

## `sources/bpf-next/arch/m68k/include/asm/pgtable.h`
Purpose: top-level page-table selector for MMU vs uClinux/NOMMU. Key symbols: includes `pgtable_mm.h` or `pgtable_no.h`, declares `paging_init()`. Integration/risk/study: umbrella header for all later paging consumers.

## `sources/bpf-next/arch/m68k/include/asm/pgtable_mm.h`
Purpose: generic m68k MMU page-table geometry plus per-backend inclusion. Key symbols: `PMD_SHIFT/PGDIR_SHIFT`, `PTRS_PER_*`, `KMAP_*`, `VMALLOC_*`, `set_pte()`, `pgprot_noncached()`, empty `update_mmu_cache_range()`. Integration/risk/study: this file defines the common VM layout and then pulls in `sun3_pgtable.h`, `mcf_pgtable.h`, or `motorola_pgtable.h`; cacheability logic is one of the main cross-backend differences.

## `sources/bpf-next/arch/m68k/include/asm/pgtable_no.h`
Purpose: trivial pgtable definitions for NOMMU builds. Key symbols: always-valid `pgd_*`, zeroed `PAGE_*`, full-range `VMALLOC_*`. Integration/risk/study: many VM abstractions are stubs because there is no hardware page table.

## `sources/bpf-next/arch/m68k/include/asm/processor.h`
Purpose: CPU/thread model definitions. Key symbols: `rdusp()/wrdusp()`, `TASK_SIZE`, `TASK_UNMAPPED_BASE`, function-code helpers `set_fc()/get_fc()`, `struct thread_struct`, `INIT_THREAD`, `start_thread()`, `KSTK_*`. Integration/risk/study: scheduler, signal, ptrace, and entry code all depend on this layout; `CONFIG_COLDFIRE_SW_A7` and CPU address-space support materially change behavior.

## `sources/bpf-next/arch/m68k/include/asm/ptrace.h`
Purpose: kernel-side ptrace/register helpers built on the uapi `pt_regs`. Key symbols: `user_mode()`, `instruction_pointer()`, `current_pt_regs()`, single/block-step feature macros. Integration/risk/study: consumed by trap/ptrace/signal code.

## `sources/bpf-next/arch/m68k/include/asm/q40_master.h`
Purpose: Q40 master chip and RTC register map. Key symbols: master MMIO offsets/macros, LED helpers, RTC registers, DAC addresses, includes `q40ints.h`. Integration/risk/study: board support and ISA-bridge style code use raw byte accessors against these fixed addresses.

## `sources/bpf-next/arch/m68k/include/asm/q40ints.h`
Purpose: Q40 interrupt numbers and register masks. Key symbols: `Q40_IRQ_*`, `Q40_IRQ_*_MASK`. Integration/risk/study: companion to `q40_master.h`; pure board interrupt description.

## `sources/bpf-next/arch/m68k/include/asm/quicc_simple.h`
Purpose: common prototypes/callback typedefs for “simple” QUICC drivers. Key symbols: SCC indices, callback typedefs, init/start/loopback prototypes, interrupt wrappers. Integration/risk/study: depends on `QUICC_BD` from another QUICC header not shown here; this is an interface header, not an implementation.

## `sources/bpf-next/arch/m68k/include/asm/raw_io.h`
Purpose: low-level raw MMIO/PIO accessors and block I/O helpers. Key symbols: `in_8/in_be16/in_be32`, `out_*`, `raw_ins*/raw_outs*`, byte-swapped variants, special Atari ROM-ISA accessors. Integration/risk/study: this is a fundamental ABI layer for many bus-specific headers; inline assembly is optimized and unrolled, so semantics are performance-oriented and hardware-sensitive.

## `sources/bpf-next/arch/m68k/include/asm/seccomp.h`
Purpose: seccomp architecture identifiers. Key symbols: `SECCOMP_ARCH_NATIVE`, `SECCOMP_ARCH_NATIVE_NR`, `SECCOMP_ARCH_NATIVE_NAME`. Integration/risk/study: tiny glue header for generic seccomp/audit code.

## `sources/bpf-next/arch/m68k/include/asm/serial.h`
Purpose: legacy serial-port defaults for ISA/Q40-like systems. Key symbols: `BASE_BAUD`, `STD_COM_FLAGS`, `SERIAL_PORT_DFNS` under `CONFIG_ISA`. Integration/risk/study: static configuration feed for 8250 serial probing.

## `sources/bpf-next/arch/m68k/include/asm/setup.h`
Purpose: kernel-side machine/CPU/MMU capability macros and memory-description globals. Key symbols: `MACH_IS_*`, `CPU_IS_*`, `MMU_IS_*`, `m68k_machtype/cputype/fputype/mmutype`, `m68k_memory[]`. Integration/risk/study: this is a central configuration matrix; many other headers compile different code paths based on these macros.

## `sources/bpf-next/arch/m68k/include/asm/signal.h`
Purpose: kernel-side signal set definitions and fast bit operations. Key symbols: `_NSIG`, `sigset_t`, `sigaddset/sigdelset/sigismember`, `__ARCH_HAS_SA_RESTORER`, includes `sigcontext.h`. Integration/risk/study: bitfield instructions are used when available, so signal-mask layout is ISA-coupled.

## `sources/bpf-next/arch/m68k/include/asm/smp.h`
Purpose: placeholder SMP header. Integration/risk/study: intentionally empty; useful mainly to note that current m68k support here is effectively UP-oriented.

## `sources/bpf-next/arch/m68k/include/asm/string.h`
Purpose: arch overrides for selected string/memory routines. Key symbols: inline `strnlen()` and `strncpy()`, extern `memmove`, builtin-backed `memcmp/memset/memcpy`. Integration/risk/study: mixes hand-written asm with compiler builtins; relevant to low-level performance and ABI expectations.

## `sources/bpf-next/arch/m68k/include/asm/sun3-head.h`
Purpose: Sun3 early boot constants. Key symbols: `KERNBASE`, `LOAD_ADDR`, function-code constants. Integration/risk/study: boot/MMU assembly depends on these fixed addresses.

## `sources/bpf-next/arch/m68k/include/asm/sun3_pgalloc.h`
Purpose: Sun3 page-table allocation/population helpers. Key symbols: `pmd_populate*()`, `pgd_alloc()`, `__pte_free_tlb`. Integration/risk/study: PMD is folded/trivial; `pgd_alloc()` clones `swapper_pg_dir` then zeroes user range.

## `sources/bpf-next/arch/m68k/include/asm/sun3_pgtable.h`
Purpose: Sun3 custom-MMU PTE/PMD definitions and helpers. Key symbols: `SUN3_PAGE_*`, `PAGE_*`, `SUN3_PMD_*`, swap encoding, `pte_*` mutators, `swapper_pg_dir/kernel_pg_dir`. Integration/risk/study: custom page-number and protection encoding differ completely from Motorola/ColdFire; cache mode is effectively always nocache in visible defaults.

## `sources/bpf-next/arch/m68k/include/asm/sun3ints.h`
Purpose: Sun3 interrupt API and vector assignments. Key symbols: `sun3_enable_irq()/disable_irq()`, `SUN3_INT_VECS`, `SUN3_VEC_*`, `sun3_intreg`. Integration/risk/study: core IRQ code and Sun3 board drivers use this shared numbering.

## `sources/bpf-next/arch/m68k/include/asm/sun3mmu.h`
Purpose: Sun3 custom MMU register map and inline accessors. Key symbols: PMEG/context counts, control-space addresses `AC_*`, bus-error bits, `sun3_get/put_{segmap,pte,context}()`, `sun3_ioremap()`. Integration/risk/study: relies on alternate function-code access via `movs.h`; all Sun3 MMU/TLB code is built on these primitives.

## `sources/bpf-next/arch/m68k/include/asm/sun3x.h`
Purpose: Sun3x fixed hardware address definitions. Key symbols: IOMMU, interrupt, ZS, LANCE, EEPROM, video, ESP, FDC bases. Integration/risk/study: pure board map used by Sun3x drivers and PROM code.

## `sources/bpf-next/arch/m68k/include/asm/sun3xflop.h`
Purpose: Sun3x-specific floppy-controller implementation helpers embedded in a header. Key symbols: FDC/FCR constants, `sun3xflop_hardint()`, `sun3xflop_init()`, `sun3x_eject()`, static `sun3x_fdc` state. Integration/risk/study: tightly coupled to global floppy core symbols and hardware MMIO; because real code lives in a header, inclusion context matters and debugging is harder.

## `sources/bpf-next/arch/m68k/include/asm/sun3xprom.h`
Purpose: Sun3x PROM entry points and mapped hardware constants. Key symbols: function pointers `sun3x_putchar/getchar/...`, reboot/abort/init helpers, PROM vector addresses, map window. Integration/risk/study: board early boot/console code uses these fixed firmware hooks directly.

## `sources/bpf-next/arch/m68k/include/asm/switch_to.h`
Purpose: inline `switch_to()` wrapper around assembly `resume`. Key symbols: `resume` entry point, register assignments for `prev/next/last`. Integration/risk/study: scheduler ABI is encoded here; comments document required register conventions.

## `sources/bpf-next/arch/m68k/include/asm/syscall.h`
Purpose: generic syscall-tracing/introspection helpers for m68k register ABI. Key symbols: `syscall_get/set_nr`, `syscall_get_error`, `syscall_get/set_arguments`, `AUDIT_ARCH_M68K`. Integration/risk/study: confirms syscall number lives in `orig_d0` and remaining arguments are in `d1` onward.

## `sources/bpf-next/arch/m68k/include/asm/syscalls.h`
Purpose: declarations for m68k-specific syscalls plus generic syscall import. Key symbols: `sys_cacheflush`, `sys_atomic_cmpxchg_32`, thread-area helpers, `sys_atomic_barrier`. Integration/risk/study: defines the arch-private syscall surface expected by syscall tables/entry code.

## `sources/bpf-next/arch/m68k/include/asm/thread_info.h`
Purpose: thread-info layout, stack sizing, and TIF flag definitions. Key symbols: `THREAD_SIZE[_ORDER]`, `struct thread_info`, `current_thread_info()`, `TIF_*` and `_TIF_*`. Integration/risk/study: entry assembly depends on exact bit positions and stack alignment rules noted in comments.

## `sources/bpf-next/arch/m68k/include/asm/timex.h`
Purpose: clock-rate and entropy hooks. Key symbols: `CLOCK_TICK_RATE` (`MCF_CLK` on ColdFire, legacy default otherwise), `cycles_t`, `random_get_entropy()`. Integration/risk/study: NTP and timekeeping use the tick-rate constant; entropy path is board-hookable.

## `sources/bpf-next/arch/m68k/include/asm/tlb.h`
Purpose: include generic TLB gather API. Integration/risk/study: no arch logic here; real behavior is in `tlbflush.h`.

## `sources/bpf-next/arch/m68k/include/asm/tlbflush.h`
Purpose: TLB flush primitives for ColdFire, classic Motorola MMUs, Sun3, and NOMMU stubs. Key symbols: `flush_tlb_*`, ColdFire `MMUOR_CNL`, 040/060 `pflush*`, Sun3 PMEG invalidation arrays. Integration/risk/study: this is the arch invalidation backend for VM changes; behavior differs radically by MMU family.

## `sources/bpf-next/arch/m68k/include/asm/traps.h`
Purpose: exception-vector numbers, status/MMU fault bits, and frame layouts. Key symbols: `VEC_*`, `PS_*`, many MMU/fault bit macros, `struct frame`, handler externs. Integration/risk/study: trap handlers, entry assembly, and fault decoding all depend on these exact layouts.

## `sources/bpf-next/arch/m68k/include/asm/uaccess.h`
Purpose: user-memory access implementation for MMU builds. Key symbols: `MOVES` abstraction (`moves` vs `move`), inline `get_user/put_user`, constant-size copy helpers with exception tables, `raw_copy_{to,from}_user`, kernel nofault macros. Integration/risk/study: this is a critical safety boundary; semantics depend on CPU address-space support and on careful fixup-table generation.

## `sources/bpf-next/arch/m68k/include/asm/unistd.h`
Purpose: kernel-side syscall feature-selection header. Key symbols: `NR_syscalls`, many `__ARCH_WANT_*` toggles. Integration/risk/study: informs generic syscall glue which legacy interfaces remain exposed on m68k.

## `sources/bpf-next/arch/m68k/include/asm/user.h`
Purpose: core-dump/user-ABI register structures. Key symbols: `user_regs_struct`, `user_m68kfp_struct`, `struct user`. Integration/risk/study: GDB/corefile compatibility is the main role; layout stability matters more than implementation detail.

## `sources/bpf-next/arch/m68k/include/asm/vga.h`
Purpose: non-PCI fallback remapping of VGA-style accesses onto raw I/O. Key symbols: `readb/writeb/writew` redefinitions when `!CONFIG_PCI`. Integration/risk/study: compatibility shim for framebuffer/VGA drivers on bus types without real PCI I/O space.

## `sources/bpf-next/arch/m68k/include/asm/video.h`
Purpose: framebuffer page-protection adjustment. Key symbols: `pgprot_framebuffer()`, uses Sun3 nocache or `_PAGE_NOCACHE030/_PAGE_NOCACHE_S`. Integration/risk/study: MMIO framebuffer mappings are forced uncached/serialized according to CPU family.

## `sources/bpf-next/arch/m68k/include/asm/virt.h`
Purpose: virtual-m68k booter ABI. Key symbols: `virt_booter_device_data`, `virt_booter_data`, `virt_bi_data`, `virt_init_IRQ()`. Integration/risk/study: platform bring-up for the QEMU “virt” target reads device MMIO/IRQ coordinates from this structure.

## `sources/bpf-next/arch/m68k/include/asm/virtconvert.h`
Purpose: inline `virt_to_phys/phys_to_virt` wrappers over `__pa/__va`. Key symbols: those helpers plus `virt_to_bus` alias on Amiga/VME. Integration/risk/study: small utility layer used widely by allocator, paging, and driver code.

## `sources/bpf-next/arch/m68k/include/asm/vmalloc.h`
Purpose: empty placeholder. Integration/risk/study: no visible arch-specific vmalloc customization here.

## `sources/bpf-next/arch/m68k/include/asm/zorro.h`
Purpose: Zorro-bus I/O accessor and remap helpers. Key symbols: `z_read*/write*`, memcpy/memset helpers, `z_remap_*`. Integration/risk/study: direct analog of `nubus.h` for Amiga Zorro devices.

## `sources/bpf-next/arch/m68k/include/uapi/asm/Kbuild`
Purpose: UAPI build rule for generated syscall header. Key symbols: `generated-y += unistd_32.h`. Integration/risk/study: ties userspace header export to generated syscall-number content.

## `sources/bpf-next/arch/m68k/include/uapi/asm/a.out.h`
Purpose: legacy `a.out` executable header ABI. Key symbols: `struct exec`, `N_*SIZE` macros. Integration/risk/study: purely ABI-facing; only relevant for old toolchains/loaders.

## `sources/bpf-next/arch/m68k/include/uapi/asm/bootinfo-amiga.h`
Purpose: Amiga-specific bootinfo tags, value enums, and versioning. Key symbols: `BI_AMIGA_*`, `AMI_*`, `CS_*`, `AMIGA_BOOTI_VERSION`. Integration/risk/study: extends generic `bootinfo.h` for Amiga boot loaders.

## `sources/bpf-next/arch/m68k/include/uapi/asm/bootinfo-apollo.h`
Purpose: Apollo-specific bootinfo tags/models. Key symbols: `BI_APOLLO_MODEL`, `APOLLO_*`. Integration/risk/study: small machine-extension header.

## `sources/bpf-next/arch/m68k/include/uapi/asm/bootinfo-atari.h`
Purpose: Atari-specific bootinfo tags and model/type values. Key symbols: `BI_ATARI_*`, `ATARI_MCH_*`, `ATARI_MACH_*`, `ATARI_BOOTI_VERSION`. Integration/risk/study: boot loader and setup parsing use these constants.

## `sources/bpf-next/arch/m68k/include/uapi/asm/bootinfo-hp300.h`
Purpose: HP300 bootinfo tags and model IDs. Key symbols: `BI_HP300_*`, `HP_*`, `HP300_BOOTI_VERSION`. Integration/risk/study: expands generic bootinfo records for HP-specific early setup.

## `sources/bpf-next/arch/m68k/include/uapi/asm/bootinfo-mac.h`
Purpose: Macintosh bootinfo tags and Gestalt/model constants. Key symbols: `BI_MAC_*`, extensive `MAC_MODEL_*`, `MAC_BOOTI_VERSION`. Integration/risk/study: large ABI surface for old Mac boot environments and platform discovery.

## `sources/bpf-next/arch/m68k/include/uapi/asm/bootinfo-q40.h`
Purpose: Q40 bootinfo version marker. Key symbols: `Q40_BOOTI_VERSION`. Integration/risk/study: minimal machine extension.

## `sources/bpf-next/arch/m68k/include/uapi/asm/bootinfo-virt.h`
Purpose: virtual-m68k bootinfo tags. Key symbols: `BI_VIRT_*`, `VIRT_BOOTI_VERSION`. Integration/risk/study: communicates QEMU/device-layout metadata from boot loader to kernel.

## `sources/bpf-next/arch/m68k/include/uapi/asm/bootinfo-vme.h`
Purpose: VME-family bootinfo tags, board IDs, and model values. Key symbols: `BI_VME_*`, `VME_TYPE_*`, `t_bdid`, per-board bootinfo versions. Integration/risk/study: firmware/bootloader passes VME board descriptors using this ABI.

## `sources/bpf-next/arch/m68k/include/uapi/asm/bootinfo.h`
Purpose: generic m68k bootinfo record format and machine/CPU/FPU/MMU enums. Key symbols: `struct bi_record`, `struct mem_info`, `BI_*` tags, `MACH_*`, `CPU_*`, `FPU_*`, `MMU_*`, bootinfo version macros. Integration/risk/study: foundational early-boot ABI shared by loaders and kernel setup code.

## `sources/bpf-next/arch/m68k/include/uapi/asm/byteorder.h`
Purpose: declares m68k as big-endian userspace ABI. Key symbols: includes `linux/byteorder/big_endian.h`. Integration/risk/study: tiny but fundamental ABI selector.

## `sources/bpf-next/arch/m68k/include/uapi/asm/cachectl.h`
Purpose: userspace constants for `cacheflush` syscall. Key symbols: `FLUSH_SCOPE_*`, `FLUSH_CACHE_*`. Integration/risk/study: direct syscall ABI contract.

## `sources/bpf-next/arch/m68k/include/uapi/asm/fcntl.h`
Purpose: m68k-specific file-open flag values layered over generic fcntl. Key symbols: `O_DIRECTORY`, `O_NOFOLLOW`, `O_DIRECT`, `O_LARGEFILE`. Integration/risk/study: userspace ABI constants only.

## `sources/bpf-next/arch/m68k/include/uapi/asm/ioctls.h`
Purpose: m68k ioctl additions. Key symbols: `FIOQSIZE`, then generic ioctls. Integration/risk/study: small userspace ABI extension.

## `sources/bpf-next/arch/m68k/include/uapi/asm/param.h`
Purpose: userspace page-size constant selection. Key symbols: `EXEC_PAGESIZE` is `4096` on uClinux, otherwise `8192`. Integration/risk/study: visible ABI difference between MMU and NOMMU configurations.

## `sources/bpf-next/arch/m68k/include/uapi/asm/poll.h`
Purpose: poll-event ABI additions. Key symbols: `POLLWRNORM`, `POLLWRBAND`. Integration/risk/study: thin wrapper on generic poll definitions.

## `sources/bpf-next/arch/m68k/include/uapi/asm/posix_types.h`
Purpose: m68k userspace type-width definitions. Key symbols: `__kernel_mode_t`, `__kernel_uid_t`, `__kernel_ipc_pid_t`, `__kernel_old_dev_t`. Integration/risk/study: ABI-critical for libc and syscall structs.

## `sources/bpf-next/arch/m68k/include/uapi/asm/ptrace.h`
Purpose: userspace ptrace register layout and request numbers. Key symbols: `PT_*` indices, `struct pt_regs`, `struct switch_stack`, `PTRACE_*` requests. Integration/risk/study: exact layout is consumed by ptrace, signal frames, and debuggers; note ColdFire-specific bitfield ordering inside `pt_regs`.

## `sources/bpf-next/arch/m68k/include/uapi/asm/setup.h`
Purpose: userspace-visible setup constant. Key symbols: `COMMAND_LINE_SIZE 256`. Integration/risk/study: tiny ABI definition used by boot/setup interfaces.

## `sources/bpf-next/arch/m68k/include/uapi/asm/sigcontext.h`
Purpose: userspace signal-frame machine context. Key symbols: `struct sigcontext` with MMU/uClinux conditional fields. Integration/risk/study: signal ABI structure; config-dependent layout is the main point to study.

## `sources/bpf-next/arch/m68k/include/uapi/asm/signal.h`
Purpose: userspace signal numbers, `sigaction`, and altstack ABI. Key symbols: `SIG*`, `SIGRTMIN/MAX`, `struct sigaction`, `stack_t`. Integration/risk/study: libc-facing header; note non-kernel `NSIG`/`sigset_t` compatibility block.

## `sources/bpf-next/arch/m68k/include/uapi/asm/stat.h`
Purpose: old/new `stat` structure ABI. Key symbols: `__old_kernel_stat`, `struct stat`, `struct stat64`, `STAT64_HAS_BROKEN_ST_INO`. Integration/risk/study: structure padding/layout is the whole story here.

## `sources/bpf-next/arch/m68k/include/uapi/asm/swab.h`
Purpose: optimized byte-swap primitives. Key symbols: `__arch_swab32` variants for ColdFire ISA A+/C vs classic m68k, `__SWAB_64_THRU_32__`. Integration/risk/study: compiler chooses these as fast paths; instruction selection depends on target ISA macros.

## `sources/bpf-next/arch/m68k/include/uapi/asm/ucontext.h`
Purpose: userspace `ucontext`/`mcontext` definitions. Key symbols: `gregset_t`, `fpregset_t`, `struct mcontext`, `struct ucontext`, `MCONTEXT_VERSION`. Integration/risk/study: signal and unwinding ABI.

## `sources/bpf-next/arch/m68k/include/uapi/asm/unistd.h`
Purpose: exported syscall-number include wrapper. Key symbols: includes generated `unistd_32.h`. Integration/risk/study: userspace syscall ABI entry point.

## `sources/bpf-next/arch/m68k/install.sh`
Purpose: `make install` helper copying kernel image and `System.map`. Key symbols: positional args `$1..$4`, rotates old files to `.old`, `sync`. Integration/risk/study: simple deployment script; arguments are unquoted, so paths with spaces would be unsafe.

## `sources/bpf-next/arch/m68k/kernel/Makefile`
Purpose: build composition for `arch/m68k/kernel`. Key symbols: `obj-*` selection for MMU flavor, PCI, DMA, kexec, proc bootinfo, U-Boot, early printk; `always-* += vmlinux.lds`. Integration/risk/study: this is the compile-time integration map for the visible kernel-side sources.

## `sources/bpf-next/arch/m68k/kernel/asm-offsets.c`
Purpose: generate assembly-visible structure offsets/constants. Key symbols: `DEFINE()` entries for `task_struct`, `thread_struct`, `thread_info`, `pt_regs`, signals, bootinfo, Amiga custom/CIA state, `M68K_FIXUP_MEMOFFSET`. Integration/risk/study: assembly files like `entry.S` rely on these generated offsets; config branches change emitted constants.

## `sources/bpf-next/arch/m68k/kernel/bootinfo_proc.c`
Purpose: preserve bootinfo records and expose them via `/proc/bootinfo`. Key symbols: `save_bootinfo()`, `bootinfo_tmp`, `bootinfo_copy`, `bootinfo_read()`, `init_bootinfo_procfs()`. Integration/risk/study: called early before allocator/proc are available, then finalized at `arch_initcall`; size is capped at 1536 bytes and oversized bootinfo is dropped.

## `sources/bpf-next/arch/m68k/kernel/dma.c`
Purpose: m68k DMA cache-maintenance helpers. Key symbols: `arch_dma_prep_coherent()`, `pgprot_dmacoherent()` for non-ColdFire, `arch_sync_dma_for_device()`. Integration/risk/study: relies on `cache_push/cache_clear` and CPU cache-mode bits; direction handling is explicit and warns on unsupported enums.

## `sources/bpf-next/arch/m68k/kernel/early_printk.c`
Purpose: early console registration for m68k. Key symbols: `early_console_instance`, `setup_early_printk()`, `unregister_early_console()`, machine-specific writers `mvme147_scc_write`, `mvme16x_cons_write`, `debug_cons_nputs`. Integration/risk/study: `early_param("earlyprintk", ...)` installs a boot console, and a late initcall unregisters the generic debug writer because it lives in init text.

## `sources/bpf-next/arch/m68k/kernel/entry.S`
Purpose: low-level exception, syscall, interrupt, signal-return, and context-switch assembly. Key symbols: `system_call`, `buserr`, `trap`, `ret_from_exception`, `resume`, `auto_inthandler`, `user_inthandler`, `sys_{fork,clone,vfork,rt_sigreturn}`, config split for ColdFire/NOMMU vs classic MMU. Integration/risk/study: this is the core control-flow hub tied to `asm-offsets`, `thread_info` flag bits, `sys_call_table`, and `resume`; study syscall exit paths, signal-return stack reshaping, and the precise register-save ABI first.
