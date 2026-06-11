## `sources/bpf-next/arch/mips/mm/pgtable-32.c`
- Purpose: 32-bit MIPS page table bootstrap. Initializes PGD slots to point at invalid tables and wires fixed mappings plus highmem pkmap state during early MM init.
- Important symbols/config: `pgd_init()` fills `USER_PTRS_PER_PGD` entries with `invalid_pte_table`; `pagetable_init()` initializes `swapper_pg_dir`, calls `fixrange_init()`, and under `CONFIG_HIGHMEM` sets `pkmap_page_table` from the PKMAP virtual range. `set_pmd_at()` is a trivial store only when `CONFIG_TRANSPARENT_HUGEPAGE`.
- Dependencies/integration: relies on global boot page-table objects such as `swapper_pg_dir`, `invalid_pte_table`, `pkmap_page_table`, and MIPS address helpers from `fixmap.h`/`pgalloc.h`.
- Risks/study notes: assumes 32-bit folded page-table layout and correct `USER_PTRS_PER_PGD` split. Highmem path is easy to overlook because it also establishes the permanent kmap PTE base.

## `sources/bpf-next/arch/mips/mm/pgtable-64.c`
- Purpose: 64-bit MIPS page table bootstrap for non-/semi-folded multi-level tables.
- Important symbols/config: `pgd_init()` chooses the invalid lower-level table pointer based on `__PAGETABLE_PUD_FOLDED`/`__PAGETABLE_PMD_FOLDED`; `pmd_init()` and `pud_init()` populate invalid next-level tables and `pmd_init()` is exported; `pagetable_init()` initializes `swapper_pg_dir`, invalid tables, and fixed mappings. `set_pmd_at()` is again a raw assignment under THP.
- Dependencies/integration: depends on architecture folding configuration and the boot-time globals `invalid_pud_table`, `invalid_pmd_table`, `invalid_pte_table`, `swapper_pg_dir`.
- Risks/study notes: the unrolled `do { ... p += 8 ... } while (p != end)` loops assume exact table sizes. This file is the 64-bit counterpart to `pgtable-32.c`, but it additionally seeds shared invalid PUD/PMD tables.

## `sources/bpf-next/arch/mips/mm/pgtable.c`
- Purpose: common PGD allocation path for new address spaces.
- Important symbols/config: `pgd_alloc()` allocates via `__pgd_alloc(mm, PGD_TABLE_ORDER)`, clears user half with `pgd_init()`, then copies kernel half from `init_mm` using `memcpy`.
- Dependencies/integration: integrates process MM setup with the boot kernel page directory; exports `pgd_alloc` for wider MM use.
- Risks/study notes: kernel mappings are inherited wholesale from `init_mm`, so correctness depends on the kernel/user split at `USER_PTRS_PER_PGD` matching the architecture layout.

## `sources/bpf-next/arch/mips/mm/physaddr.c`
- Purpose: checked wrappers around virtual-to-physical and symbol-to-physical translation.
- Important symbols/config: `__debug_virt_addr_valid()` permits `MAX_DMA_ADDRESS` specially and otherwise validates only linear kernel addresses, with `CONFIG_EVA`/`CONFIG_HIGHMEM` affecting the rule. `__virt_to_phys()` warns on misuse and delegates to `__virt_to_phys_nodebug()`. `__phys_addr_symbol()` bounds-checks against `_text`..`_end`.
- Dependencies/integration: used by generic kernel address translation paths; exports both helpers.
- Risks/study notes: these are debug-oriented guardrails, not strong safety barriers. The special-case allowance for `MAX_DMA_ADDRESS` is intentional compatibility debt.

## `sources/bpf-next/arch/mips/mm/sc-debugfs.c`
- Purpose: debugfs control surface for MIPS L2 cache prefetch state.
- Important symbols/config: `sc_prefetch_read()` exposes `Y\n`/`N\n`; `sc_prefetch_write()` parses booleans with `kstrtobool_from_user()` and calls `bc_prefetch_enable()`/`bc_prefetch_disable()`. `sc_debugfs_init()` creates `l2cache/prefetch` under `mips_debugfs_dir` via `late_initcall`.
- Dependencies/integration: depends on `bcache` ops exposing prefetch controls and on debugfs infrastructure.
- Risks/study notes: no capability checks beyond file mode bits. Behavior is only meaningful on backends that implement prefetch hooks.

## `sources/bpf-next/arch/mips/mm/sc-ip22.c`
- Purpose: SGI Indy/IP22 secondary-cache management backend.
- Important symbols/config: `indy_sc_wipe()` is hand-written MIPS3 assembly that enters 64-bit mode temporarily and writes through a cache alias window; `indy_sc_wback_invalidate()` handles wraparound in the physically indexed cache; `indy_sc_enable()`/`indy_sc_disable()` toggle the cache via CP0 and magic addresses; `indy_sc_probe()` reads EEPROM byte 17 for size.
- Dependencies/integration: registers a `struct bcache_ops indy_sc_ops` into global `bcops` from `indy_sc_init()`.
- Risks/study notes: highly hardware-specific magic constants and CP0 sequencing. Zero-length DMA flushes BUG, and the aliasing/wrap logic is a likely regression hotspot.

## `sources/bpf-next/arch/mips/mm/sc-mips.c`
- Purpose: generic MIPS32/MIPS64 L2 cache backend, including CM/GCR prefetch support.
- Important symbols/config: `mips_sc_wback_inv()`/`mips_sc_inv()` call `blast_*scache_range`; prefetch is controlled via CM 2.5+ GCR registers in `mips_sc_prefetch_enable/disable/is_enabled`; `mips_sc_is_activated()`, `mips_sc_probe_cm3()`, and `mips_sc_probe()` derive cache geometry from CP0 config or GCR config, with XBurst machine-specific overrides.
- Dependencies/integration: populates `current_cpu_data.scache`, sets `MIPS_CPU_INCLUSIVE_CACHES`, installs `mips_sc_ops` into `bcops`.
- Risks/study notes: much of the probing trusts implementation-defined `config2` fields and platform conventions; the comment already calls out that this should ideally become platform-specific.

## `sources/bpf-next/arch/mips/mm/sc-r5k.c`
- Purpose: R5000 secondary-cache management.
- Important symbols/config: fixed 32-byte lines, page-granular invalidate (`SC_PAGE`); `r5k_dma_cache_inv_sc()` invalidates page-at-a-time or blasts whole cache; `r5k_sc_enable/disable()` flip `R5K_CONF_SE`; `r5k_sc_probe()` derives cache size from `R5K_CONF_SS` when `CONF_SC` indicates presence.
- Dependencies/integration: exposes `r5k_sc_ops` via global `bcops`.
- Risks/study notes: invalidate granularity is coarse by design because the cache is physically indexed write-through. The logic assumes config bits are trustworthy.

## `sources/bpf-next/arch/mips/mm/sc-rm7k.c`
- Purpose: RM7000 secondary and tertiary cache management.
- Important symbols/config: fixed 256 KiB secondary cache, probed tertiary cache. `rm7k_sc_wback_inv()`/`rm7k_sc_inv()` flush L2 and optionally page-invalidate the tertiary cache; `run_uncached()` wrappers enable caches safely; `__probe_tcache()` discovers tertiary size by tag wraparound.
- Dependencies/integration: initializes `current_cpu_data.scache` and `tcache`, installs `rm7k_sc_ops`.
- Risks/study notes: probing and enablement depend on uncached execution and low-level tag operations; tertiary-cache presence/size is inferred, not enumerated.

## `sources/bpf-next/arch/mips/mm/tlb-funcs.S`
- Purpose: reserves executable space for synthesized TLB handlers and exports boundaries for runtime patching.
- Important symbols/config: `tlbmiss_handler_setup_pgd` starts as an infinite loop placeholder; `handle_tlbm`, `handle_tlbs`, and `handle_tlbl` are just `.space FASTPATH_SIZE * 4`.
- Dependencies/integration: `tlbex.c` fills these code regions at runtime and uses the exported end labels for bounds checking.
- Risks/study notes: this file is intentionally inert until `build_tlb_refill_handler()` runs. ABI-wise, symbol placement and reserved size are what matter.

## `sources/bpf-next/arch/mips/mm/tlb-r3k.c`
- Purpose: R2000/R3000-style TLB maintenance and refill setup.
- Important symbols/config: implements `local_flush_tlb_*`, `__update_tlb()`, `add_wired_entry()`, and `tlb_init()`. Uses ASID-aware probing, explicit `BARRIER` nops, and a reserved wired-entry floor of 8.
- Dependencies/integration: depends on `cpu_context()`, `drop_mmu_context()`, CP0 entry registers, and `build_tlb_refill_handler()` from `tlbex.c`.
- Risks/study notes: direct CP0 programming plus hand-managed hazards make this fragile. `__update_tlb()` skips debugger-induced faults by checking `current->active_mm`.

## `sources/bpf-next/arch/mips/mm/tlb-r4k.c`
- Purpose: R4000-style TLB maintenance, wired-entry support, hugepage capability probing, PM restore, and TLB uniquification.
- Important symbols/config: `local_flush_tlb_*` handle MMID/non-MMID, HTW stop/start, FTLB invalidation, and Loongson micro-TLB flushing. `__update_tlb()` handles normal and huge PMD-leaf entries. `add_wired_entry()`, `add_temporary_entry()`, `has_transparent_hugepage()`, `r4k_tlb_uniquify*()`, and `r4k_tlb_configure()` are the core setup pieces. `ntlb=` boot parameter can restrict visible TLB entries.
- Dependencies/integration: central runtime TLB implementation for many MIPS CPUs; integrates with CPU PM via notifier and with handler synthesis via `build_tlb_refill_handler()`.
- Risks/study notes: dense hazard management and many CPU-feature branches. `r4k_tlb_uniquify()` exists to avoid firmware-installed TLB conflicts; that boot handoff behavior is a key study point.

## `sources/bpf-next/arch/mips/mm/tlbex-fault.S`
- Purpose: assembly slow-path page-fault trampolines used by generated TLB handlers.
- Important symbols/config: macro `tlb_do_page_fault` builds `tlb_do_page_fault_0` and `_1`, saving full state, storing `CP0_BADVADDR` into `PT_BVADDR`, then calling `do_page_fault(write_flag)` and returning through `ret_from_exception`.
- Dependencies/integration: `tlbex.c` branches to these symbols when fastpath checks fail.
- Risks/study notes: minimal but ABI-sensitive; stack frame layout must match `SAVE_ALL`/`PT_*` conventions.

## `sources/bpf-next/arch/mips/mm/tlbex.c`
- Purpose: runtime synthesis engine for MIPS TLB refill/load/store/modify handlers plus supporting page-walker and XPA/HTW setup.
- Important symbols/config: key state includes `mips_xpa_disabled`, `handler_reg_save[]`, `scratch_reg`, `pgd_reg`, labels/relocs buffers, and handler code buffers. Major builders include `build_*refill_handler`, `build_*tlb*_handler`, `build_setup_pgd`, `build_get_pmde64/build_get_pgde32`, `build_update_entries`, hugepage helpers, HTW/XPA configuration, and `build_tlb_refill_handler()`. Boot params `noxpa` and many `cpu_has_*`/config branches materially change emitted code.
- Dependencies/integration: consumes reserved text slots from `tlb-funcs.S`, slow paths from `tlbex-fault.S`, and the micro-assembler API from `uasm*.c`. It is the bridge between MM metadata layout and exception-time execution.
- Risks/study notes: this is one of the highest-risk files in the subset. Correctness depends on CPU errata workarounds, branch-delay accounting, page-table folding configuration, hugepage/XPA/HTW modes, and code-size fitting into fixed exception slots.

## `sources/bpf-next/arch/mips/mm/uasm-micromips.c`
- Purpose: microMIPS encoding backend for the tiny runtime micro-assembler.
- Important symbols/config: `insn_table_MM[]` maps abstract opcodes to microMIPS encodings and supported operand fields; `build_bimm()`, `build_jimm()`, `build_insn()`, and `__resolve_relocs()` encode instructions and PC16 relocations, including little-endian halfword swapping.
- Dependencies/integration: includes shared generator scaffolding from `"uasm.c"` and is used indirectly by `tlbex.c` when microMIPS code needs to be emitted.
- Risks/study notes: many abstract opcodes are marked unsupported with `{0,0}`; callers must avoid them. Endianness handling is specific and easy to break.

## `sources/bpf-next/arch/mips/mm/uasm-mips.c`
- Purpose: classic MIPS ISA encoding backend for the micro-assembler, including MIPSr6 opcode differences.
- Important symbols/config: `insn_table[]` covers the supported instruction subset; `M6()` handles R6 encodings such as `cache/ll/sc/pref`; `build_insn()` emits the final word; `__resolve_relocs()` patches PC16 branches.
- Dependencies/integration: paired with shared `uasm.c` helpers and used heavily by `tlbex.c` and the BPF JIT emit wrappers.
- Risks/study notes: support varies by `CONFIG_CPU_MIPSR6`; unsupported abstract instructions panic at build time.

## `sources/bpf-next/arch/mips/mm/uasm.c`
- Purpose: shared micro-assembler core: opcode metadata, field packers, emit wrappers, label/relocation machinery, and convenience branch helpers.
- Important symbols/config: defines `enum opcode`, `struct insn`, bitfield packers like `build_rs/build_simm`, the macro-generated `uasm_i_*` emitters, address helpers `UASM_i_LA*`, relocation APIs (`uasm_r_mips_pc16`, `uasm_resolve_relocs`, `uasm_copy_handler`), and labeled branch helpers `uasm_il_*`.
- Dependencies/integration: textual-included by both encoding backends; foundational for runtime code generation in `tlbex.c`.
- Risks/study notes: this is infrastructure, so subtle packing or relocation bugs propagate everywhere. The instruction set here is intentionally partial, not a general assembler.

## `sources/bpf-next/arch/mips/mobileye/Kconfig`
- Purpose: Kconfig entry point for Mobileye EyeQ MIPS platforms and optional FIT image device-tree inclusion.
- Important symbols/config: `choice` among `MACH_EYEQ5`, `MACH_EYEQ6H`, `MACH_EYEQ6LPLUS`; `FIT_IMAGE_FDT_EPM5` depends on `MACH_EYEQ5` and controls inclusion of the EPM5 FDT in a FIT image.
- Dependencies/integration: gated by `if EYEQ`; feeds build-time platform selection and image composition.
- Risks/study notes: this file only selects variants; no runtime code here. The FIT-related option assumes U-Boot consumption.

## `sources/bpf-next/arch/mips/mobileye/Makefile`
- Purpose: placeholder Makefile for the Mobileye subtree.
- Important symbols/config: only SPDX header; no objects listed.
- Dependencies/integration: likely relies on parent Makefiles or generated image rules elsewhere.
- Risks/study notes: empty by design in this visible subset; do not infer missing build products from here.

## `sources/bpf-next/arch/mips/mobileye/board-epm5.its.S`
- Purpose: FIT image configuration fragment adding the EyeQ5 EPM5 board DTB.
- Important symbols/config: defines `fdt-mobileye-epm5` image using `/incbin/("boot/dts/mobileye/eyeq5-epm5.dtb")`, SHA1 hash, and a default `conf-1` tying `kernel` to this FDT.
- Dependencies/integration: intended to be combined with a broader FIT image description where the `kernel` image already exists.
- Risks/study notes: string says `"Mobileeye MP5 Device Tree"`/`"Mobileye EPM5 Linux kernel"`; image naming consistency matters to boot tooling.

## `sources/bpf-next/arch/mips/mobileye/vmlinux.its.S`
- Purpose: generic FIT image template for a MIPS kernel payload.
- Important symbols/config: macros `KERNEL_NAME`, `ADDR_CELLS`, `VMLINUX_BINARY`, `VMLINUX_COMPRESSION`, `VMLINUX_LOAD_ADDRESS`, `VMLINUX_ENTRY_ADDRESS`, and `ADDR_BITS` shape the emitted DTS. Provides a default config with only a `kernel` image.
- Dependencies/integration: intended as a preprocessed ITS source; board-specific fragments like `board-epm5.its.S` extend configurations.
- Risks/study notes: correctness depends entirely on macro expansion from the build system.

## `sources/bpf-next/arch/mips/mti-malta/Makefile`
- Purpose: build list for Malta platform support.
- Important symbols/config: builds `malta-dtshim.o`, init/irq/memory/platform/setup/time objects; adds `scripts/dtc/libfdt` include path specifically for `malta-dtshim.o`.
- Dependencies/integration: declares the Malta board-support package and the FDT shim’s libfdt dependency.
- Risks/study notes: only `malta-dtshim.o` gets the extra include path, which is an important hint about local libfdt API usage.

## `sources/bpf-next/arch/mips/mti-malta/malta-dtshim.c`
- Purpose: runtime FDT patcher for Malta, mainly to synthesize `/memory` and remove/fix up the GIC description when hardware doesn’t match the DT.
- Important symbols/config: `malta_scon()` classifies the system controller; `gen_fdt_mem_array()` models `MEM_MAP_V1/V2`; `append_memory()` derives `physical_memsize` from firmware env/cmdline and writes `memory` + `linux,usable-memory`; `remove_gic()` disables or retargets interrupts if no usable GIC exists; `malta_dt_shim()` opens, edits, packs, and returns the adjusted FDT.
- Dependencies/integration: uses libfdt, firmware env/cmdline, Malta controller registers, optional CM/GIC probing, and global `physical_memsize`.
- Risks/study notes: mutable DT logic is highly platform-assumptive. The memory-map handling around the 256 MiB I/O hole and EVA mode is central to Malta boot behavior.

## `sources/bpf-next/arch/mips/mti-malta/malta-init.c`
- Purpose: Malta PROM/firmware early init and system-controller setup.
- Important symbols/config: detects core/system-controller revisions, maps controller register blocks, programs GT64120/Bonito/MSC PCI endianness and DMA windows, sets I/O port base, installs NMI/EJTAG vectors, initializes firmware cmdline/memory, configures early console from `modetty0`, probes CPC, and selects SMP ops.
- Dependencies/integration: depends on YAMON/firmware helpers, Malta hardware register macros, and generic MIPS exception/SMP setup.
- Risks/study notes: early hardware setup is branchy and controller-specific. The `switch` includes declarations inside the `case` block and manually loops forever on unknown controllers.

## `sources/bpf-next/arch/mips/mti-malta/malta-int.c`
- Purpose: Malta interrupt-controller glue, especially South Bridge i8259 polling and CoreHi fatal handling.
- Important symbols/config: `mips_pcibios_iack()` performs a PCI IACK cycle differently per system controller; `corehi_irqdispatch()` dumps controller-specific diagnostic registers then `die()`s; `arch_init_irq()` reserves i8259 virqs, initializes irqchips, optionally MSC interrupt routing, and requests the CoreHi IRQ.
- Dependencies/integration: interfaces between generic MIPS IRQ code, i8259, MSC/GIC/VEIC modes, and Malta controller registers.
- Risks/study notes: controller dispatch paths are hardware-specific and fatal on unexpected CoreHi interrupts. Reserving i8259 descriptors early is a subtle but important ordering fix.

## `sources/bpf-next/arch/mips/mti-malta/malta-memory.c`
- Purpose: Malta memory-init hooks and EVA-specific free-init-pages adaptation.
- Important symbols/config: global `physical_memsize`; `fw_meminit()` installs `free_init_pages_eva_malta` when `CONFIG_EVA`; `mips_cdmm_phys_base()` returns a fixed “typically unused” address.
- Dependencies/integration: small board-specific add-on to generic firmware memory discovery and EVA handling.
- Risks/study notes: most real memory sizing happens in `malta-dtshim.c`; this file mostly provides Malta-specific hooks.

## `sources/bpf-next/arch/mips/mti-malta/malta-platform.c`
- Purpose: registers Malta platform devices, mainly UARTs.
- Important symbols/config: `uart8250_data[]` defines two SuperIO UARTs and one CBUS UART with endianness-sensitive `iotype`; `malta_uart8250_device` is registered from `malta_add_devices()` via `device_initcall`.
- Dependencies/integration: plugs Malta serial devices into generic `serial8250` platform support.
- Risks/study notes: ordering is deliberate so the CBUS UART does not become `ttyS0`. The CBUS UART clock is doubled versus the standard ports.

## `sources/bpf-next/arch/mips/mti-malta/malta-setup.c`
- Purpose: Malta platform memory/setup stage after early PROM init.
- Important symbols/config: reserves standard ISA I/O regions, may enable floppy SuperIO, sets DMA coherency policy in `plat_setup_iocoherency()` for Bonito or IOCU systems, appends `pci_clock=` from board jumpers, optionally registers VGA screen info, exposes `plat_get_fdt()`, and runs `malta_dt_shim()` plus `__dt_setup_arch()` in `plat_mem_setup()`.
- Dependencies/integration: combines firmware cmdline, DT handoff, Malta board resources, PCI init, DMA model, and console/video quirks.
- Risks/study notes: coherency mode is a critical integration point; user-supplied `iobcuncached`/`debug` cmdline options alter hardware setup.

## `sources/bpf-next/arch/mips/mti-malta/malta-time.c`
- Purpose: Malta timer/RTC/GIC timebase setup and IRQ routing helpers.
- Important symbols/config: `estimate_frequencies()` measures CPU and GIC clocks against RTC second boundaries; `get_c0_fdc_int()`, `get_c0_perfcount_int()`, and `get_c0_compare_int()` choose VEIC/GIC/CPU interrupt routes; `init_rtc()` enforces 32 KHz RTC mode; `plat_time_init()` publishes rounded CPU/GIC frequencies and may patch the DT `clock-frequency` of `mti,gic-timer`.
- Dependencies/integration: couples RTC CMOS, CP0 count, optional GIC counter, device tree, and Malta interrupt topology.
- Risks/study notes: frequency measurement depends on RTC update timing and uses IRQ-disabled sampling. The GIC DT patching path is runtime mutation, not static DT data.

## `sources/bpf-next/arch/mips/n64/Makefile`
- Purpose: build list for Nintendo 64 support.
- Important symbols/config: builds `init.o` and `irq.o`.
- Dependencies/integration: very small board-support package.
- Risks/study notes: no conditionals or extra flags; platform surface is intentionally minimal.

## `sources/bpf-next/arch/mips/n64/init.c`
- Purpose: Nintendo 64 board init, simple device registration, framebuffer bring-up, memory sizing, and timer frequency.
- Important symbols/config: defines system IRQ names; `prom_init()` only initializes cmdline; `n64_platform_init()` registers `n64audio`, `n64cart`, `n64joy`, allocates a 64-byte-aligned framebuffer, programs RDP/video registers from `ntsc_320[]`, and registers a `simple-framebuffer`; `plat_mem_setup()` fixes `iomem_resource` and adds 8 MiB RAM; `plat_time_init()` sets `mips_hpt_frequency`.
- Dependencies/integration: uses platform devices rather than DT, directly pokes memory-mapped N64 hardware, and depends on `virt_to_phys()` for framebuffer placement.
- Risks/study notes: the framebuffer programming path is very hardware-specific and assumes NTSC 320x240 mode. Memory is hard-coded to 8 MiB in this visible subset.

## `sources/bpf-next/arch/mips/n64/irq.c`
- Purpose: Nintendo 64 IRQ bootstrap.
- Important symbols/config: `arch_init_irq()` simply calls `mips_cpu_irq_init()`.
- Dependencies/integration: relies entirely on generic CPU IRQ support.
- Risks/study notes: minimal shim; board-specific interrupt distribution is not implemented here.

## `sources/bpf-next/arch/mips/net/Makefile`
- Purpose: build selection for MIPS eBPF JIT objects.
- Important symbols/config: always builds `bpf_jit_comp.o` when `CONFIG_BPF_JIT`; adds `bpf_jit_comp32.o` on 32-bit kernels else `bpf_jit_comp64.o`.
- Dependencies/integration: shows the JIT is split into shared logic plus ABI-width-specific backends.
- Risks/study notes: width choice is compile-time, not runtime.

## `sources/bpf-next/arch/mips/net/bpf_jit_comp.c`
- Purpose: shared top-level eBPF JIT logic and common emit helpers for MIPS 32/64 backends.
- Important symbols/config: `struct jit_context` consumers use descriptor tables with `JIT_DESC_CONVERT`; helpers include stack save/restore (`push_regs/pop_regs`), branch target/offset calculation, move/ALU/JMP emitters, atomic LL/SC emitters, byte-swap helpers, branch-range conversion (`setup_jmp*`, `finish_jmp`), and `bpf_int_jit_compile()`. Config-dependent behavior includes Loongson/R10000 LL/SC workarounds and `CONFIG_CPU_DADDI_WORKAROUNDS`.
- Dependencies/integration: depends on width-specific `build_prologue/build_epilogue/build_insn`, the micro-assembler API, BPF core allocation/locking helpers, and CPU feature flags.
- Risks/study notes: multi-pass branch relaxation is the core algorithmic feature. Correctness hinges on descriptor convergence and on mapping eBPF zero-extension semantics onto MIPS behavior.

## `sources/bpf-next/arch/mips/net/bpf_jit_comp.h`
- Purpose: shared definitions for the MIPS eBPF JIT.
- Important symbols/config: declares MIPS register numbers, `MIPS_JMP_MASK`, `JIT_MAX_ITERATIONS`, pseudo-ops `JIT_JNSET/JIT_JNOP`, descriptor flag `JIT_DESC_CONVERT`, and `struct jit_context`. Provides the `emit()` macro over `uasm_i_*`, LL/SC workaround macros, register access/clobber tracking, and function prototypes for shared and per-width JIT stages.
- Dependencies/integration: central contract between `bpf_jit_comp.c` and the 32/64-bit backend implementations.
- Risks/study notes: this header encodes calling/stack assumptions and workaround policy; any backend mismatch against these conventions will miscompile programs.
