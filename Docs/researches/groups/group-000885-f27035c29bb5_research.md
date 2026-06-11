## `sources/bpf-next/arch/sparc/include/asm/hypervisor.h`
- Purpose: master sun4v hypervisor ABI header. It documents trap calling conventions, enumerates trap/function numbers and error codes, and exposes C prototypes for the kernel-side wrappers that issue those traps.
- Key symbols/config: `HV_FAST_TRAP`, hyper-fast trap numbers, `HV_E*` status codes, service IDs for CPU/MMU/PCI/LDC/TOD/console/perf/etc., and ABI-visible structs such as `hv_tsb_descr`, `hv_fault_status`, `hv_trap_trace_*`, `hv_mmu_statistics`, `hv_ncs_*`. Offset macros mirror struct layout, so this header doubles as a binary layout contract for C and assembly.
- Dependencies/integration: used by sun4v-specific low-level code, MMU context code, LDC, interrupt, PCI/IOMMU, perf, machine-description, and reboot/power paths. `__ASSEMBLER__` guards separate C structs/prototypes from assembly-visible constants.
- Risks/study notes: alignment/reserved-argument rules are pervasive and easy to violate; many APIs have partial-progress semantics (`RET1` length/count) and “must continue calling” behavior; comments define undefined behavior for invalid TTEs/permanent mappings; DAX/CCB flag macros rely on `BIT()`/`GENMASK()` from other includes, so include order matters.

## `sources/bpf-next/arch/sparc/include/asm/idprom.h`
- Purpose: defines the SPARC IDPROM layout and init entrypoint.
- Key symbols/config: `struct idprom` contains format, machine type, MAC address, manufacture date, 24-bit serial, checksum, and reserved bytes; exported globals are `idprom` and `idprom_init()`.
- Dependencies/integration: includes `linux/types.h`; consumed by platform-identification code such as machine-type decoding.
- Risks/study notes: `id_sernum:24` is a bitfield, so layout/endian assumptions matter if code copies raw PROM bytes directly into the struct.

## `sources/bpf-next/arch/sparc/include/asm/intr_queue.h`
- Purpose: names sun4v interrupt-queue head/tail register offsets accessed through `ASI_QUEUE`.
- Key symbols/config: `INTRQ_*_HEAD` and `INTRQ_*_TAIL` for CPU, device, resumable, and non-resumable mondo queues.
- Dependencies/integration: low-level interrupt delivery/queue management code uses these offsets when programming or polling queue registers.
- Risks/study notes: pure offsets only; correctness depends entirely on matching the right queue type and ASI.

## `sources/bpf-next/arch/sparc/include/asm/io-unit.h`
- Purpose: describes the sun4d IO-UNIT DVMA translation hardware and kernel bookkeeping for its page table/bitmap allocator.
- Key symbols/config: fixed DMA window constants (`IOUNIT_DMA_BASE/SIZE`, `IOUNIT_DVMA_SIZE`), IOPTE bit definitions (`IOUPTE_*`), `struct iounit_struct`, and bitmap partition constants `IOUNIT_BMAP*`.
- Dependencies/integration: pulls in `spinlock`, page-table, and page definitions; used by sun4d DVMA allocation and SBUS DMA translation code.
- Risks/study notes: the DMA aperture is fixed at 64MB with the last 1MB reserved, so fragmentation/allocator policy matters; comments note unknown streaming-cache programming details.

## `sources/bpf-next/arch/sparc/include/asm/io.h`
- Purpose: common SPARC I/O shim selecting `io_32.h` vs `io_64.h` and defining big-endian convenience accessors.
- Key symbols/config: `readb_be/readw_be/readl_be` and matching writes are mapped to `__raw_*`, then `asm-generic/io.h` is included.
- Dependencies/integration: central include for driver MMIO/PIO access; arch width is selected by `__sparc__` and `__arch64__`.
- Risks/study notes: on SPARC, “raw” and regular accessors differ in endian/ASI behavior, so the `_be` aliases are meaningful rather than cosmetic.

## `sources/bpf-next/arch/sparc/include/asm/io_32.h`
- Purpose: 32-bit SPARC MMIO/PIO helpers, `ioremap` declarations, and SBUS-specific accessor variants.
- Key symbols/config: inline `memset_io`, `memcpy_{from,to}io`, `sbus_read*`/`sbus_write*`, `ioport_map`, `pci_iounmap`, and capability stubs `sbus_can_dma_64bit()` / `sbus_can_burst64()`.
- Dependencies/integration: includes `linux/ioport.h` and `asm-generic/io.h`; drivers and bus code use these helpers for device access on 32-bit systems.
- Risks/study notes: copies are byte-at-a-time loops, so correctness is simple but performance is poor; SBUS accessors are plain volatile dereferences with no explicit barriers beyond what callers impose.

## `sources/bpf-next/arch/sparc/include/asm/io_64.h`
- Purpose: 64-bit SPARC low-level I/O implementation using SPARC ASIs for physical-bypass loads/stores and endian-sensitive device access.
- Key symbols/config: `__raw_read*`/`__raw_write*` use `ASI_PHYS_BYPASS_EC_E` for big-endian accesses; normal `read*`/`write*` use `ASI_PHYS_BYPASS_EC_E_L` for little-endian PCI-style accesses; `ioremap()` is effectively identity, and SBUS helpers reuse raw big-endian access.
- Dependencies/integration: includes `asm/asi.h`, `asm/page.h`, and generic PCI iomap support; this is the core implementation behind most sparc64 driver I/O.
- Risks/study notes: the distinction between raw, PCI, and SBUS paths is architectural, not stylistic; `ioremap_np()` always returns `NULL`; because physical I/O space is directly addressable, mapping bugs can silently become “wrong address” bugs rather than map/unmap failures.

## `sources/bpf-next/arch/sparc/include/asm/ioctls.h`
- Purpose: arch wrapper for uapi ioctl numbers with legacy aliasing.
- Key symbols/config: includes `<uapi/asm/ioctls.h>` and redefines `TIOCGETC`, `TIOCGETP`, `TIOCGLTC`, `TIOCSLTC`, `TIOCSETP`, `TIOCSETN`, `TIOCSETC` to internal `__*` names.
- Dependencies/integration: tty/ioctl users get the SPARC UAPI plus historical names.
- Risks/study notes: tiny compatibility header; the only meaningful behavior is preserving old ioctl spellings.

## `sources/bpf-next/arch/sparc/include/asm/iommu-common.h`
- Purpose: shared SPARC IOMMU map-table allocator metadata and public allocator/free APIs.
- Key symbols/config: pool sizing constants, `struct iommu_pool`, `struct iommu_map_table`, flags `IOMMU_HAS_LARGE_POOL`, `IOMMU_NO_SPAN_BOUND`, `IOMMU_NEED_FLUSH`, and exported helpers `iommu_tbl_pool_init`, `iommu_tbl_range_alloc`, `iommu_tbl_range_free`.
- Dependencies/integration: consumed by sparc64 IOMMU/ATU implementations and DMA-mapping code.
- Risks/study notes: allocator behavior depends on `table_shift`, pool partitioning, and lazy-flush policy; span-boundary rules are explicit state, so callers must match hardware constraints.

## `sources/bpf-next/arch/sparc/include/asm/iommu.h`
- Purpose: dispatch header choosing `iommu_32.h` or `iommu_64.h`.
- Key symbols/config: no local ABI besides the width-selection preprocessor logic.
- Dependencies/integration: common include point for DMA/IOMMU code.
- Risks/study notes: all semantics live in the width-specific headers.

## `sources/bpf-next/arch/sparc/include/asm/iommu_32.h`
- Purpose: sun4m IOMMU register map, fault/status bit definitions, IOPTE format, and minimal helper state.
- Key symbols/config: `struct iommu_regs`, control/status bitfields (`IOMMU_CTRL_*`, `IOMMU_AFSR_*`, `IOMMU_SBCFG_*`, `IOMMU_MFSR_*`, `IOMMU_MID_*`), `IOPTE_*`, `struct iommu_struct`, and inline invalidation helpers.
- Dependencies/integration: used by sun4m SBUS DVMA setup and fault handling; depends on page and bitmap types.
- Risks/study notes: register layout is page-structured and hardware-specific; invalidation helpers only flush TLB/page state and rely on higher-level code to manage table updates and ordering.

## `sources/bpf-next/arch/sparc/include/asm/iommu_64.h`
- Purpose: sparc64 IOMMU and ATU metadata definitions for legacy IOMMU and newer IOTSB/ATU-style DMA translation.
- Key symbols/config: 64-bit `IOPTE_*` bits, `struct iommu_arena`, `struct atu_iotsb`, `struct atu`, `struct iommu`, `struct strbuf`, and `iommu_table_init()`.
- Dependencies/integration: builds on `iommu-common.h`; feeds sparc64 DMA mapping, context allocation, and streaming-buffer management.
- Risks/study notes: there are two translation models here (`iommu.tbl` and `atu`); drivers must not assume a single flat IOMMU backend. `DECLARE_BITMAP(ctx_bitmap, IOMMU_NUM_CTXS)` shows the hardware context count is first-class state.

## `sources/bpf-next/arch/sparc/include/asm/irq.h`
- Purpose: width-dispatch wrapper for SPARC IRQ definitions.
- Key symbols/config: selects `irq_32.h` vs `irq_64.h`.
- Dependencies/integration: shared include point for interrupt code and drivers.
- Risks/study notes: all meaningful content is in the arch-width subheaders.

## `sources/bpf-next/arch/sparc/include/asm/irq_32.h`
- Purpose: minimal 32-bit SPARC IRQ namespace and SBI init declaration.
- Key symbols/config: `NR_IRQS 64`, `irq_canonicalize(irq)`, `sun4d_init_sbi_irq()`, and `NO_IRQ`.
- Dependencies/integration: used by 32-bit interrupt subsystem and legacy sun4d setup.
- Risks/study notes: very small IRQ space compared with sparc64; any code assuming large logical IRQ ranges is wrong on this side.

## `sources/bpf-next/arch/sparc/include/asm/irq_64.h`
- Purpose: sparc64 interrupt controller constants and core interrupt-building APIs.
- Key symbols/config: IMAP/ICLR register fields, `NR_IRQS 2048`, builders like `build_irq()`, `sun4v_build_irq()`, MSI helpers, allocator/free APIs, softint accessors, and per-CPU hardirq/softirq stack externs.
- Dependencies/integration: central to mapping firmware/hypervisor interrupt IDs into Linux IRQs on sun4u/sun4v.
- Risks/study notes: interrupt identity is built from hardware register fragments (`IGN`, `INO`, target IDs), so bad field interpretation causes wrong IRQ routing; MSI build/destroy calls are split by platform family.

## `sources/bpf-next/arch/sparc/include/asm/irqflags.h`
- Purpose: wrapper selecting width-specific local IRQ flag helpers.
- Key symbols/config: width-dispatch only.
- Dependencies/integration: included by generic IRQ save/restore macros.
- Risks/study notes: semantics differ materially between PSR-based sparc32 and PIL-based sparc64.

## `sources/bpf-next/arch/sparc/include/asm/irqflags_32.h`
- Purpose: 32-bit local interrupt flag API built around `%psr`.
- Key symbols/config: declarations for `arch_local_irq_restore/save/enable`, inline `arch_local_save_flags()`, `arch_local_irq_disable()`, and disabled-state tests using `PSR_PIL`.
- Dependencies/integration: depends on `asm/psr.h`; forms the backend of `local_irq_*()` on sparc32.
- Risks/study notes: `arch_local_irq_disable()` delegates to `arch_local_irq_save()` and discards the saved value, so callers must use the proper save/restore API when state matters.

## `sources/bpf-next/arch/sparc/include/asm/irqflags_64.h`
- Purpose: sparc64 local interrupt flag API using `%pil`.
- Key symbols/config: inline save/restore/enable/disable helpers, disabled tests, and `arch_local_irq_save()` logic that preserves `PIL_NMI` while raising normal IRQ masking to `PIL_NORMAL_MAX`.
- Dependencies/integration: depends on `asm/pil.h`; this is the architecture backend for IRQ state management.
- Risks/study notes: comments explain an important invariant: only `0`, `PIL_NORMAL_MAX`, and `PIL_NMI` should be programmed. Code that writes arbitrary PIL values would violate these assumptions.

## `sources/bpf-next/arch/sparc/include/asm/jump_label.h`
- Purpose: SPARC implementation of static keys/jump labels.
- Key symbols/config: `JUMP_LABEL_NOP_SIZE`, `arch_static_branch()`, `arch_static_branch_jump()`, `jump_label_t`, and `struct jump_entry`.
- Dependencies/integration: emits `__jump_table` entries using `asm goto`; used by generic static-branch infrastructure.
- Risks/study notes: jump-table fields are stored as 32-bit words, so relocation/layout assumptions are strict; the default path always returns `false` until runtime patching flips the branch.

## `sources/bpf-next/arch/sparc/include/asm/kdebug.h`
- Purpose: width-dispatch wrapper for kernel-debugger support.
- Key symbols/config: selects `kdebug_32.h` vs `kdebug_64.h`.
- Dependencies/integration: used by trap/oops/debugger integration code.
- Risks/study notes: actual debugger ABI differs sharply by width.

## `sources/bpf-next/arch/sparc/include/asm/kdebug_32.h`
- Purpose: old sparc32 kernel-debugger interface definitions.
- Key symbols/config: `DEBUG_BP_TRAP`, `struct kernel_debug`, `linux_dbvec`, `sp_enter_debugger()`, `SP_ENTER_DEBUGGER`, and `enum die_val`.
- Dependencies/integration: boot/debugger handoff uses a PROM-passed vector in `%o1`; C and assembly offsets are both exposed.
- Risks/study notes: this is an old out-of-kernel debugger ABI, not KGDB; `SP_ENTER_DEBUGGER` validates the vector by peeking at memory content, so stale pointers are dangerous.

## `sources/bpf-next/arch/sparc/include/asm/kdebug_64.h`
- Purpose: minimal sparc64 trap-debug declarations.
- Key symbols/config: `bad_trap(struct pt_regs *, long)` and a richer `enum die_val` covering debug traps, BPT, single-step, NMI, watchdog, and TL1 cases.
- Dependencies/integration: consumed by sparc64 die/trap handling and debugging paths.
- Risks/study notes: the enum encodes trap-source taxonomy used elsewhere for reporting/notifier logic.

## `sources/bpf-next/arch/sparc/include/asm/kgdb.h`
- Purpose: SPARC KGDB architecture contract.
- Key symbols/config: architecture-dependent `BUFMAX`, `enum regnames` register numbering for GDB packets, `NUMREGBYTES`, `kgdb_trap()`, `arch_kgdb_breakpoint()`, `BREAK_INSTR_SIZE`, and `CACHE_FLUSH_IS_SAFE`.
- Dependencies/integration: trap handlers and KGDB packet code use this to marshal registers in the right order for GDB.
- Risks/study notes: register numbering differs substantially between sparc32 and sparc64; any mismatch breaks remote debugging.

## `sources/bpf-next/arch/sparc/include/asm/kprobes.h`
- Purpose: sparc64 kprobes ABI and per-CPU bookkeeping.
- Key symbols/config: trap instruction encodings `BREAKPOINT_INSTRUCTION`/`_2`, `kprobe_opcode_t`, `MAX_INSN_SIZE`, `flush_insn_slot()`, `arch_specific_insn`, `prev_kprobe`, `kprobe_ctlblk`, and trap/fault entrypoints.
- Dependencies/integration: sits on top of SPARC trap instructions `ta 0x70/0x71`; used only under `CONFIG_KPROBES`.
- Risks/study notes: instruction emulation space is two 32-bit instructions max, so complex probed instructions likely need special handling elsewhere.

## `sources/bpf-next/arch/sparc/include/asm/ldc.h`
- Purpose: high-level Logical Domain Channel API for sun4v/LDOM communication.
- Key symbols/config: `ldom_*` control helpers, `struct ldc_channel_config`, mode/debug/state/event constants, channel lifecycle (`ldc_alloc/bind/connect/...`), I/O APIs, mapping permissions, `struct ldc_trans_cookie`, and shared-memory/copy helpers.
- Dependencies/integration: directly includes `asm/hypervisor.h`; this is the driver-facing layer above the raw HV LDC services.
- Risks/study notes: mode semantics differ sharply between `RAW` and handshake-based modes; the header explicitly tells drivers how to react to `LDC_EVENT_RESET`, which is a good clue for studying state-machine code.

## `sources/bpf-next/arch/sparc/include/asm/leon.h`
- Purpose: LEON-specific MMU, cache, IRQ, SMP, and page-table constants plus bypass-register helpers.
- Key symbols/config: LEON MMU register offsets, diagnostic flag bits, IRQ masks, cache/system-control helpers (`sparc_leon3_*`), page-table geometry macros, cache config structs, and many LEON platform init/SMP entrypoints.
- Dependencies/integration: LEON platform code, IRQ/timer setup, MMU/cache management, and board discovery all depend on this header; many helpers use LEON-specific ASIs.
- Risks/study notes: visible syntax issue: `#define LEON_PAGE_SIZE_LEON 2)` has an extra `)` in the `PAGE_SIZE_LEON_16K` branch. Also, this header mixes register bit definitions, inline asm, MMU geometry, and SMP hooks, so include consumers pull in a broad platform contract.

## `sources/bpf-next/arch/sparc/include/asm/leon_amba.h`
- Purpose: LEON AMBA Plug-and-Play register maps, device IDs, and software structures for bus scanning and device discovery.
- Key symbols/config: UART/timer/PS2/IRQMP register bits, register-map structs for IRQ controller/UART/GPTIMER, AMBA bus tables, APB/AHB device descriptors, global LEON bus/timer/IRQ state, and large vendor/device ID tables.
- Dependencies/integration: boot-time LEON device-tree probing and on-chip peripheral drivers use these definitions heavily.
- Risks/study notes: maxima like `AMBA_MAXAPB_DEVS` and fixed table sizes are hard-coded; the header is effectively the board-discovery schema for LEON SoCs.

## `sources/bpf-next/arch/sparc/include/asm/leon_pci.h`
- Purpose: platform hook for LEON PCI host initialization.
- Key symbols/config: `struct leon_pci_info` packages `pci_ops`, I/O and memory resources, bus-number resource, and `map_irq`; `leon_pci_init()` wires a `platform_device` into that state.
- Dependencies/integration: used by LEON PCI host controller glue.
- Risks/study notes: minimal abstraction; callers must populate host resources and callbacks correctly.

## `sources/bpf-next/arch/sparc/include/asm/lsu.h`
- Purpose: bit definitions for the SPARC64 LSU control register.
- Key symbols/config: watchpoint masks/enables, parity mask, MMU enable bits, and cache enable bits (`LSU_CONTROL_*`).
- Dependencies/integration: low-level MMU/cache/watchpoint code uses these masks when reading/writing LSU control state.
- Risks/study notes: these are raw architectural bits with no helper functions here; misuse would directly change cache/MMU state.

## `sources/bpf-next/arch/sparc/include/asm/machines.h`
- Purpose: decodes `idprom` machine type fields into architecture and machine subtypes.
- Key symbols/config: `struct Sun_Machine_Models`, `SM_ARCH_MASK`, `SM_TYP_MASK`, and named machine constants for LEON and classic sun4m models.
- Dependencies/integration: platform-identification logic combines this with `idprom.h`.
- Risks/study notes: comments explicitly say some values are ambiguous for `SM_SUN4M_OBP` and require OpenBoot consultation; the table is not sufficient on its own.

## `sources/bpf-next/arch/sparc/include/asm/mbus.h`
- Purpose: MBUS CPU-module taxonomy, errata flags, and helpers to read CPU/module IDs.
- Key symbols/config: `enum mbus_module`, global module/revision externs, `HWBUG_*` flags, vendor/revision constants for Ross/Viking/LSI/Fujitsu, and inline `get_cpuid()` / `get_modid()`.
- Dependencies/integration: low-level cache/MMU/platform code uses this to tailor behavior to module errata.
- Risks/study notes: this is legacy-silicon support; error-handling paths likely branch on the `HWBUG_*` bitmap elsewhere.

## `sources/bpf-next/arch/sparc/include/asm/mc146818rtc.h`
- Purpose: common SPARC RTC wrapper and lock declaration.
- Key symbols/config: `rtc_lock` plus width dispatch to `mc146818rtc_32.h` or `_64.h`.
- Dependencies/integration: RTC/CMOS code includes this for serialized register access and port macros.
- Risks/study notes: actual port mapping differs by width/platform.

## `sources/bpf-next/arch/sparc/include/asm/mc146818rtc_32.h`
- Purpose: sparc32 CMOS/RTC register access macros.
- Key symbols/config: default `RTC_PORT(x) = 0x70 + x`, `RTC_ALWAYS_BCD 1`, `CMOS_READ`, `CMOS_WRITE`, and `RTC_IRQ 8`.
- Dependencies/integration: uses `outb_p`/`inb_p` from `asm/io.h`; shared RTC code can call generic macros.
- Risks/study notes: comments say “binary mode” but the macro is `RTC_ALWAYS_BCD 1`; study callsites before assuming actual encoding semantics.

## `sources/bpf-next/arch/sparc/include/asm/mc146818rtc_64.h`
- Purpose: sparc64 CMOS/RTC access macros using a runtime `cmos_regs` base.
- Key symbols/config: `extern unsigned long cmos_regs`, `RTC_PORT(x)`, `RTC_ALWAYS_BCD 0`, and `CMOS_READ/WRITE`.
- Dependencies/integration: same macro interface as sparc32 but platform code must initialize `cmos_regs`.
- Risks/study notes: unlike sparc32, there is no fixed ISA port base baked in.

## `sources/bpf-next/arch/sparc/include/asm/mdesc.h`
- Purpose: machine-description API for sun4v systems.
- Key symbols/config: grab/release discipline via `struct mdesc_handle`, node/arc iteration helpers, property accessors, notifier registration, `union md_node_info`, CPU/page-size fill helpers, and `sun4v_mdesc_init()`.
- Dependencies/integration: depends on `cpumask` and PROM types; used by CPU enumeration, virtual device discovery, and sun4v topology setup.
- Risks/study notes: returned property/name pointers are explicitly only valid inside a `mdesc_grab()` / `mdesc_release()` critical section; callers must copy data they keep.

## `sources/bpf-next/arch/sparc/include/asm/memctrl.h`
- Purpose: simple registration API for DIMM/physical-address pretty-printers.
- Key symbols/config: `dimm_printer_t`, `register_dimm_printer()`, `unregister_dimm_printer()`.
- Dependencies/integration: memory-controller or ECC reporting code can plug in platform-specific address-to-DIMM decoding.
- Risks/study notes: the interface is intentionally tiny; actual dispatch policy lives elsewhere.

## `sources/bpf-next/arch/sparc/include/asm/mman.h`
- Purpose: SPARC-specific `mmap`/protection validation hooks, with sparc64 ADI support.
- Key symbols/config: `arch_mmap_check`, `sparc_mmap_check()`, and on sparc64 `arch_calc_vm_prot_bits`, `arch_validate_prot`, `arch_validate_flags`, `ipi_set_tstate_mcde()`, and `VM_SPARC_ADI` enablement logic.
- Dependencies/integration: tied into generic mmap/prot handling; depends on `adi_64.h`, `pt_regs`, and `mm_cpumask`.
- Risks/study notes: enabling `PROT_ADI` mutates current registers, mm context, and broadcasts IPIs. ADI is rejected for `VM_PFNMAP`, `VM_MIXEDMAP`, and mergeable VMAs.

## `sources/bpf-next/arch/sparc/include/asm/mmu.h`
- Purpose: width-dispatch wrapper for MMU type definitions.
- Key symbols/config: selects `mmu_32.h` or `mmu_64.h`.
- Dependencies/integration: common include point for MMU and page-table code.
- Risks/study notes: all substantive behavior is width-specific.

## `sources/bpf-next/arch/sparc/include/asm/mmu_32.h`
- Purpose: minimal sparc32 MMU context type definitions.
- Key symbols/config: `mm_context_t` is an `unsigned long`; exports `srmmu_ctx_table_phys`.
- Dependencies/integration: 32-bit MMU code and context-switch code use this as the MM context representation.
- Risks/study notes: intentionally thin header; actual SRMMU behavior is elsewhere.

## `sources/bpf-next/arch/sparc/include/asm/mmu_64.h`
- Purpose: sparc64 MMU context/TSB metadata and context-bit encoding.
- Key symbols/config: context width/masks (`CTX_*`), TSB entry alignment, `struct tsb`, `struct tsb_config`, TSB indices (`MM_TSB_BASE/HUGE`), ADI tag-storage descriptor, and `mm_context_t` containing TSB config, `hv_tsb_descr[]`, `adi`, and tag storage.
- Dependencies/integration: includes `asm/hypervisor.h`; low-level MMU setup, TSB management, ADI, and context switching all depend on these ABI-stable fields.
- Risks/study notes: `CTX_VALID()` compares version bits against `tlb_context_cache`, so contexts are versioned rather than simply numbered; `mm_context_t` is large and lock-bearing, not a scalar token.

## `sources/bpf-next/arch/sparc/include/asm/mmu_context.h`
- Purpose: width-dispatch wrapper for MMU context lifecycle/switch helpers.
- Key symbols/config: selects `mmu_context_32.h` or `_64.h`.
- Dependencies/integration: included by scheduler/MM code.
- Risks/study notes: semantics differ substantially by width.

## `sources/bpf-next/arch/sparc/include/asm/mmu_context_32.h`
- Purpose: sparc32 MMU context lifecycle API declarations.
- Key symbols/config: `init_new_context`, `destroy_context`, `switch_mm`, and `activate_mm`.
- Dependencies/integration: hooks into generic MM context code through `asm-generic/mm_hooks.h` and `asm-generic/mmu_context.h`.
- Risks/study notes: header is declaration-only; implementation details such as context allocation pressure are elsewhere.

## `sources/bpf-next/arch/sparc/include/asm/mmu_context_64.h`
- Purpose: sparc64 MMU context allocation and switch logic, including inline fast paths.
- Key symbols/config: global context allocator state, `get_new_mmu_context()`, `__tsb_context_switch()`, `tsb_context_switch_ctx()`, `tsb_grow()`, `smp_tsb_sync()`, `load_secondary_context`, inline `switch_mm()`, ADI save/restore hooks, and `mm_untag_mask()`.
- Dependencies/integration: ties together `mm->context`, TSB hardware programming, CPU masks, TLB flushing, and ADI thread state.
- Risks/study notes: the long comment in `switch_mm()` documents a real stale-TSB race and explains why the code always reloads secondary context/TSB state. This header contains nontrivial logic, not just declarations, so it is core study material.

## `sources/bpf-next/arch/sparc/include/asm/mmzone.h`
- Purpose: NUMA lookup externs for sparc64.
- Key symbols/config: `numa_cpu_lookup_table[]` and `numa_cpumask_lookup_table[]` under `CONFIG_NUMA`.
- Dependencies/integration: NUMA-aware scheduling/memory code can query CPU-to-node mappings through these arrays.
- Risks/study notes: declaration-only header.

## `sources/bpf-next/arch/sparc/include/asm/mxcc.h`
- Purpose: Viking MXCC external cache/controller register definitions and a few inline access helpers.
- Key symbols/config: register offsets, control/error bitfields (`MXCC_CTL_*`, `MXCC_ERR_*`), and helpers for stream source/destination and control register reads/writes.
- Dependencies/integration: legacy cache controller support uses ASI `ASI_M_MXCC`.
- Risks/study notes: helper sequences are register-protocol-specific and use global registers (`g2/g3`) in inline asm; this is very hardware-coupled code.

## `sources/bpf-next/arch/sparc/include/asm/nmi.h`
- Purpose: NMI/watchdog interface declarations.
- Key symbols/config: `nmi_init()`, `perfctr_irq()`, `nmi_adjust_hz()`, `nmi_active`, and start/stop watchdog helpers.
- Dependencies/integration: perf counter interrupts and NMI watchdog code consume this interface.
- Risks/study notes: declaration-only; behavior depends on platform-specific implementations.

## `sources/bpf-next/arch/sparc/include/asm/ns87303.h`
- Purpose: register/bit definitions for the National Semiconductor PC87303 SuperIO and a helper to modify its config registers safely.
- Key symbols/config: register indices, per-register bit masks, reserved-bit masks, global `ns87303_lock`, and inline `ns87303_modify()`.
- Dependencies/integration: parport and other SuperIO-attached drivers use this helper via `asm/io.h`.
- Risks/study notes: `ns87303_modify()` masks out reserved bits before updating, which is the main correctness rule here. It writes the new value twice to `port + 1`, suggesting device-specific programming protocol.

## `sources/bpf-next/arch/sparc/include/asm/obio.h`
- Purpose: sun4d on-board I/O physical layout constants and low-level helpers for bus watcher/cache-controller access.
- Key symbols/config: CSR/ECSR/BW/BB/CC base calculations, status bits, and inline helpers like `bw_get_intr_mask()`, `bw_set_prof_limit()`, `cc_get_ipen()`, `cc_set_imsk()`, `cc_set_igen()`.
- Dependencies/integration: used by sun4d interrupt, timer, boot-bus, and cache-controller support; relies on control/MXCC ASIs.
- Risks/study notes: all addresses assume the specific 36-bit PA layout described in comments; portability is effectively zero.

## `sources/bpf-next/arch/sparc/include/asm/opcodes.h`
- Purpose: assembler-level opcode encodings for SPARC crypto/checksum instructions.
- Key symbols/config: field-encoding macros (`F3F`, `RS*`, `RD`, `IMM*`) and `.word` emitters for CRC32C, MD5/SHA, AES, DES, and Camellia instructions plus MOVXTOD/MOVDTOX helpers.
- Dependencies/integration: hand-written assembly can include this header to emit ISA instructions not expressed conveniently by mnemonics/toolchains.
- Risks/study notes: everything is raw encoding. A bad field macro or register argument silently generates the wrong instruction.

## `sources/bpf-next/arch/sparc/include/asm/openprom.h`
- Purpose: core OpenBoot PROM/romvec data structures and device-tree property formats.
- Key symbols/config: `struct linux_romvec`, PROM versioned device ops, node ops, memory-list and boot-arg structs, `linux_prom_*` register/range/PCI/intmap formats, and `PROMREG_MAX`/`PROMINTR_MAX`.
- Dependencies/integration: this is the firmware ABI substrate for both oplib variants and early boot/platform probing.
- Risks/study notes: many structs are version-specific or width-specific; this header is ABI-sensitive and must match firmware layout exactly.

## `sources/bpf-next/arch/sparc/include/asm/oplib.h`
- Purpose: width-dispatch wrapper for the higher-level PROM library API.
- Key symbols/config: selects `oplib_32.h` vs `_64.h`.
- Dependencies/integration: common include for PROM consumers.
- Risks/study notes: actual APIs differ notably across widths.

## `sources/bpf-next/arch/sparc/include/asm/oplib_32.h`
- Purpose: 32-bit SPARC OpenPROM library API.
- Key symbols/config: `romvec`, PROM version globals, `prom_init()`, reboot/halt/printf/console helpers, CPU start, device-tree traversal/property APIs, range-application helpers, and CPU lookup helpers; also exports `prom_lock`.
- Dependencies/integration: wraps the low-level `linux_romvec` firmware interface from `openprom.h`.
- Risks/study notes: this API still exposes PROM-version branching (`V0/V2/V3/P1275`) as real runtime state, so consumers must tolerate old firmware behaviors.

## `sources/bpf-next/arch/sparc/include/asm/oplib_64.h`
- Purpose: sparc64 PROM library API for P1275-style firmware.
- Key symbols/config: PROM version/root/chosen globals, `prom_init()`, console/reboot/halt/power-off helpers, SMP CPU start/stop/idle hooks, sleep/wakeup, MMU mapping/TLB-load helpers, device-tree/property APIs, `prom_map/unmap`, and CIF entrypoints.
- Dependencies/integration: sits above PROM client-interface code and below platform/boot code.
- Risks/study notes: compared with sparc32, this API includes much richer MMU/power-management support; `prom_map` mode bits are a key firmware-side mapping ABI.

## `sources/bpf-next/arch/sparc/include/asm/page.h`
- Purpose: width-dispatch wrapper for page and address-translation definitions.
- Key symbols/config: selects `page_32.h` vs `page_64.h`.
- Dependencies/integration: universal page/include entrypoint.
- Risks/study notes: platform VA/PA mapping semantics are width-specific.

## `sources/bpf-next/arch/sparc/include/asm/page_32.h`
- Purpose: sparc32 page helpers, page-table scalar types, physical-bank description, and VA/PA translation macros.
- Key symbols/config: `clear_page`, `copy_page`, `clear_user_page`, `copy_user_page`, `struct sparc_phys_banks`, strict-vs-scalar `pte_t/iopte_t/...`, `PAGE_OFFSET 0xf0000000`, `phys_base`, `pfn_base`, `__pa/__va`, `virt_addr_valid`, and `TASK_UNMAPPED_BASE`.
- Dependencies/integration: core MM, page-table, and early-memory code use this as the 32-bit address model.
- Risks/study notes: type-check mode is optional via `STRICT_MM_TYPECHECKS`; actual kernel VA-to-PA translation depends on runtime `phys_base`, not a pure constant offset.

## `sources/bpf-next/arch/sparc/include/asm/page_64.h`
- Purpose: sparc64 page helpers, huge-page geometry, typed page-table wrappers, and VA-hole policy.
- Key symbols/config: huge page shifts/sizes, `DCACHE_ALIASING_POSSIBLE`, `clear_page`/user-page copy hooks, `STRICT_MM_TYPECHECKS`, `sparc64_va_hole_*`, `VA_EXCLUDE_*`, `TASK_UNMAPPED_BASE`, `MAX_PHYS_ADDRESS_BITS`, `PAGE_OFFSET`, `__pa/__va`, and `virt_addr_valid`.
- Dependencies/integration: central to sparc64 MM layout, THP/hugetlb setup, and user address-space placement.
- Risks/study notes: unlike sparc32, `PAGE_OFFSET` is a runtime variable, and user mappings avoid a VA hole plus 4GB guard zones on each side.

## `sources/bpf-next/arch/sparc/include/asm/parport.h`
- Purpose: parport wrapper selecting sparc64-specific support or the generic implementation.
- Key symbols/config: sparc64 gets `parport_64.h`; others fall back to `asm-generic/parport.h`.
- Dependencies/integration: parport subsystem include point.
- Risks/study notes: only sparc64 carries custom DMA/platform glue here.

## `sources/bpf-next/arch/sparc/include/asm/parport_64.h`
- Purpose: sparc64 ECPP/parport implementation glue, including fake ISA-DMA-style APIs backed by EBUS DMA and an OF platform driver.
- Key symbols/config: DMA-lock shims, `struct sparc_ebus_info`, static DMA-slot state/bitmap, request/free/enable/disable DMA helpers, `ecpp_probe()`, `ecpp_remove()`, OF match table, platform driver, and `parport_pc_find_nonpci_ports()`.
- Dependencies/integration: ties together `parport_pc`, OF/platform devices, `ebus_dma`, and `ns87303` SuperIO config.
- Risks/study notes: this header contains full function definitions and static storage, not just declarations, so it must be included very narrowly. Probe logic branches on parent OF node name `"dma"` and mutates SuperIO config registers directly.

## `sources/bpf-next/arch/sparc/include/asm/pbm.h`
- Purpose: SPARC PCI bus-module pseudo-driver state shared with PCI device probing.
- Key symbols/config: `struct linux_pbm_info` records PROM identity and first bus number plus `pci_bus *`; `struct pcidev_cookie` links a Linux PCI device to PBM state and the corresponding PROM node.
- Dependencies/integration: used by PCI host bridge code and OBP-aware PCI drivers; depends on `pci.h`, `oplib.h`, and `prom.h`.
- Risks/study notes: the header preserves sparc64-style PBM abstractions even though the comment says sparc only has `pcic`, so there is intentional compatibility layering here.
