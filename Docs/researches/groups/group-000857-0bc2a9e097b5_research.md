## `sources/bpf-next/arch/riscv/include/asm/pgalloc.h`
RISC-V MMU page-table allocation/population helpers. Key symbols are `pmd_populate*`, `pud_populate`, `p4d_populate*`, `pgd_populate*`, `pgd_alloc`, and TLB teardown helpers like `__pte_free_tlb`; they translate virtual table addresses to PFNs and encode `_PAGE_TABLE`. Depends on generic pgalloc, MM types, and TLB gather APIs; integrates with multi-level page-table setup while honoring runtime `pgtable_l4_enabled`/`pgtable_l5_enabled`. Risk/study point: the runtime folding checks mean 64-bit configurations can behave as 3-, 4-, or 5-level tables, so free/populate helpers are intentionally conditional.

## `sources/bpf-next/arch/riscv/include/asm/pgtable-32.h`
RV32 page-table geometry and PTE-bit definitions layered on `pgtable-nopmd`. It fixes `PGDIR_SHIFT=22`, `MAX_POSSIBLE_PHYSMEM_BITS=34`, `_PAGE_PFN_MASK=GENMASK(31,10)`, and makes L4/L5 enable flags compile-time-false stubs. Integration role is providing the 32-bit branch of `asm/pgtable.h`; risk is low but important detail is that cache/IO memory type bits are all zero on RV32 here.

## `sources/bpf-next/arch/riscv/include/asm/pgtable-64.h`
RV64 page-table geometry, entry types (`p4d_t`, `pud_t`, `pmd_t`), memory-type encodings, and folding-aware accessors. Important symbols include runtime `pgtable_l4_enabled`/`pgtable_l5_enabled`, Svnapot helpers, Svpbmt/T-Head memory-type selection via `ALT_*`, and leaf/present/set helpers for `pud`, `p4d`, and `pgd`. It integrates the runtime-selectable SV39/SV48/SV57 layout into generic MM code; major risk is that many macros are runtime-dependent, so seemingly constant sizes like `PGDIR_SHIFT` are not compile-time constants on RV64.

## `sources/bpf-next/arch/riscv/include/asm/pgtable-bits.h`
Common RISC-V page-table bit assignments. It defines base PTE flags, `_PAGE_SOFT_DIRTY`/`_PAGE_UFFD_WP` behavior gated by `SVRSW60T59B`, `_PAGE_TABLE`, `_PAGE_PROT_NONE`, `_PAGE_PFN_SHIFT`, and `_PAGE_LEAF`. This file is foundational for all PTE encoding/decoding; study note is that some software bits move into high architectural bits only when the extension exists, otherwise they collapse to zero.

## `sources/bpf-next/arch/riscv/include/asm/pgtable.h`
Top-level RISC-V virtual-memory layout and PTE/PMD/PUD/PGD manipulation API. It defines kernel/user VA layout (`KERNEL_LINK_ADDR`, `VMALLOC_*`, `BPF_JIT_REGION_*`, `TASK_SIZE`, `VA_BITS`), protection templates (`PAGE_*`, `PAGE_KERNEL_*`), PTE/PMD helpers, TLB update hooks, swap encoding, THP helpers, and safe higher-level setters. Dependencies span page-table subheaders, CPU feature alternatives, page-table checking, TLB flush, compat mode, and sparsemem; this is the central contract between arch MMU code and generic Linux MM. Risk/study points: many semantics depend on optional ISA extensions (`SVNAPOT`, `SVADU`, `SVVPTC`, T-Head PMA handling), and some helpers intentionally treat temporary THP split states as “present”.

## `sources/bpf-next/arch/riscv/include/asm/probes.h`
Minimal arch-specific probe instruction metadata shared by kprobes/uprobes. It defines `probe_opcode_t`, `probes_handler_t`, `arch_probe_insn`, and `arch_specific_insn` under `CONFIG_KPROBES`. Integration role is giving trap/probe code a place to store original instruction bytes plus a simulation handler and restore address; risk is mostly ABI coupling with probe backends.

## `sources/bpf-next/arch/riscv/include/asm/processor.h`
Core per-task CPU-state declarations and processor-facing helpers. Key content includes mmap window constants, `thread_struct` with integer/FPU/vector/envcfg/user-CFI state, vector-context flag bitfields, prefetch helpers using ZICBOP alternatives, `task_pt_regs`, `start_thread`, hartid lookup helpers, unaligned/tagged-address prctl entry points, and signal-stack minimum export. It integrates scheduler, trap, vector, and prctl subsystems; biggest study point is the dense `riscv_v_flags` contract for preemptible kernel vector state.

## `sources/bpf-next/arch/riscv/include/asm/ptrace.h`
Kernel trap-frame layout and register accessor helpers. `struct pt_regs` stores GPRs, status/badaddr/cause, and `orig_a0`; helpers expose instruction pointer, stack/frame pointer, return value, kernel arguments, IRQ state, and generic register lookup by offset. This file underpins syscall entry, tracing, unwinding, and ftrace preparation; risk is ABI sensitivity because `user_regs_struct` must remain a prefix-compatible userspace view.

## `sources/bpf-next/arch/riscv/include/asm/runtime-const.h`
Runtime constant patching infrastructure using self-described placeholder instructions and text patching. Important pieces are `runtime_const_ptr`, `runtime_const_shift_right_32`, `runtime_const_init`, and low-level fixups `__runtime_fixup_32`, `__runtime_fixup_ptr`, `__runtime_fixup_shift`; 64-bit paths use alternatives for ZBA/ZBKB-optimized constant assembly. It depends on alternative/text-patching/cacheflush machinery and is forbidden for modules. Risk/study point: this is live text rewriting with explicit icache maintenance and endianness-aware instruction parcel updates.

## `sources/bpf-next/arch/riscv/include/asm/sbi.h`
Large interface header for the RISC-V Supervisor Binary Interface. It enumerates SBI extensions/FIDs, PMU/event formats, NaCl/FWFT/MPXY/debug-trigger shared-memory layouts, return codes, and declares all public SBI call wrappers plus version/error helpers and static-key RFENCE selection. Integration role is the firmware boundary for timers, IPIs, remote fences, suspend/reset, PMU, debug console, and KVM-facing features. Risk/study points: many enums double as stable firmware ABI, and the header supports both legacy SBI v0.1 and newer extension-based SBI.

## `sources/bpf-next/arch/riscv/include/asm/scs.h`
Assembler-only shadow call stack support macros. Under `CONFIG_SHADOW_CALL_STACK` it loads/saves SCS pointers in `gp` for init, IRQ, and current task contexts; otherwise macros expand to nothing. Integration role is trap/entry assembly support; study note is that SCS state is threaded through `thread_info.scs_sp`.

## `sources/bpf-next/arch/riscv/include/asm/seccomp.h`
Arch seccomp identity constants. It maps native audit arch, syscall count, and printable name to either riscv64 or riscv32 while reusing generic seccomp logic. Integration role is filter ABI tagging; very small but user-visible.

## `sources/bpf-next/arch/riscv/include/asm/sections.h`
RISC-V section boundary declarations plus text-range tests. `is_va_kernel_text()` and `is_va_kernel_lm_alias_text()` classify addresses against `_start`..`__init_data_begin` and their linear-map aliases. It depends on generic sections and `lm_alias()`, and is used by patching/unwinding/introspection code; risk is that the definition of “text” intentionally includes init text until `__init_data_begin`.

## `sources/bpf-next/arch/riscv/include/asm/semihost.h`
Very small semihosting UART helper. `smh_putc()` emits a debugger/semihosting `ebreak` sequence with a specific register protocol and alignment constraints. Integration role is low-level console output in semihosting environments; risk is that it hardcodes the semihost trap convention.

## `sources/bpf-next/arch/riscv/include/asm/set_memory.h`
API for changing kernel/direct-map page attributes. Under `CONFIG_MMU` it declares RW/RO/X/NX setters, `set_kernel_memory()`, direct-map validity helpers, and `kernel_page_present`; without MMU they stub out. It also defines section/PECOFF alignment constants influenced by `CONFIG_STRICT_KERNEL_RWX`; integration is module/text protection and linear-map management.

## `sources/bpf-next/arch/riscv/include/asm/signal32.h`
Compat signal-frame hook declaration. If `CONFIG_COMPAT` is enabled it declares `compat_setup_rt_frame`, otherwise it provides a stub returning `-1`. Integration role is simple feature gating for 32-bit-on-64-bit signal setup.

## `sources/bpf-next/arch/riscv/include/asm/simd.h`
Policy helper for whether kernel code may use vector/SIMD state. `may_use_simd()` rejects hardirq/NMI, coordinates with preemptible kernel vector state, and on non-vector builds always returns false. It depends on current-thread vector bookkeeping and IRQ/preempt state; study point is that “SIMD” here is really RISC-V vector usage, not a separate ISA class.

## `sources/bpf-next/arch/riscv/include/asm/smp.h`
RISC-V SMP interface and hartid mapping API. It declares logical-CPU↔hartid maps, IPI send/setup hooks, secondary entry, hotplug helpers, and `raw_smp_processor_id()`; UP builds reduce to trivial stubs tied to `boot_cpu_hartid`. Integration role is scheduler/irq/cpu-hotplug plumbing. Risk/study point: hartid mapping is explicit, not identity-based.

## `sources/bpf-next/arch/riscv/include/asm/soc.h`
SoC early-init registration API using linker tables. `SOC_EARLY_INIT_DECLARE` emits `of_device_id` records into `__soc_early_init_table`, and `soc_early_init()` walks them. Integration role is board/SoC-specific early hooks before fuller driver init.

## `sources/bpf-next/arch/riscv/include/asm/sparsemem.h`
Sparsemem tuning constants. When `CONFIG_SPARSEMEM` is enabled it fixes `MAX_PHYSMEM_BITS` to 56 on RV64 or 32 on RV32 and `SECTION_SIZE_BITS=27`. Integration role is memory model sizing; notable detail is this differs from `MAX_POSSIBLE_PHYSMEM_BITS` in pgtable headers.

## `sources/bpf-next/arch/riscv/include/asm/spinlock.h`
Spinlock backend selection layer. It can multiplex queued vs ticket spinlocks via static key `qspinlock_key` under `CONFIG_RISCV_COMBO_SPINLOCKS`, otherwise selects one backend directly, and always includes `qrwlock`. Integration role is arch lock implementation with runtime tuning; risk is branch-key dependency during early boot.

## `sources/bpf-next/arch/riscv/include/asm/stackprotector.h`
Boot-time stack canary initialization. `boot_init_stack_canary()` seeds `current->stack_canary` and, unless per-task canaries are enabled, also updates global `__stack_chk_guard`. Tiny but security-critical; it must only run in non-returning early contexts.

## `sources/bpf-next/arch/riscv/include/asm/stacktrace.h`
Stack walking/backtrace interface. It defines `stackframe { fp, ra }`, declares `walk_stackframe()`/`dump_backtrace()`, provides `on_thread_stack()`, and declares per-CPU overflow stacks for `CONFIG_VMAP_STACK`. Integration role is unwind/debug code; study point is frame-pointer oriented unwinding.

## `sources/bpf-next/arch/riscv/include/asm/string.h`
Arch overrides for memcpy/memset/memmove and, when KASAN generic/tags are absent, common string ops. Under KASAN it remaps plain names to `__mem*` variants for unsanitized internal use and disables FORTIFY via `__NO_FORTIFY`. Integration role is optimized libc-style primitives plus sanitizer interop; risk is macro remapping side effects.

## `sources/bpf-next/arch/riscv/include/asm/suspend.h`
Suspend/hibernate CPU-context ABI. `struct suspend_context` stores `pt_regs` plus CSR/MMU state, and the header declares low-level suspend/resume, CSR save/restore, hibernation save/restore, SBI suspend helpers, and `in_suspend`. Integration role is CPU PM and hibernation assembly/C coordination; risk is strict layout dependence for resume code.

## `sources/bpf-next/arch/riscv/include/asm/swab.h`
Byte-swap acceleration using ZBB `rev8` when alternatives/toolchain support are available. It defines inline `__arch_swab16/32/64`, with RV32 `swab64` composed from 32-bit halves. Integration role is fast endian conversion; study point is runtime extension gating combined with compile-time fallback macros.

## `sources/bpf-next/arch/riscv/include/asm/switch_to.h`
Task context-switch helpers for FPU, vector, envcfg, and icache handling. Important symbols are `fstate_*`, `has_fpu()`, `envcfg_update_bits`, `switch_to_should_flush_icache()`, and the `switch_to` macro sequencing FPU/vector save-restore, optional icache flush, envcfg write, and low-level `__switch_to`. Integration role is scheduler context switching; risk is high because it coordinates lazy state protocols across optional ISA features.

## `sources/bpf-next/arch/riscv/include/asm/sync_core.h`
Core-serialization helpers for user return and cross-CPU icache sync requests. `sync_core_before_usermode()` emits `fence.i`, and SMP `prepare_sync_core_cmd()` marks an `mm`’s `icache_stale_mask`. Integration role is executable memory coherency; study note is that xRET is explicitly treated as non-serializing on RISC-V.

## `sources/bpf-next/arch/riscv/include/asm/syscall.h`
Arch syscall register ABI helpers and dispatch shim. It defines getters/setters for syscall nr, args, return/error, `syscall_handler()` choosing compat vs native tables based on `SR_UXL`, and declares RISC-V-specific syscalls like `flush_icache` and `hwprobe`. Integration role is ptrace/seccomp/audit/syscall-entry glue; risk is that compat detection is tied directly to saved status bits.

## `sources/bpf-next/arch/riscv/include/asm/syscall_table.h`
Simple width-based include switch for generated syscall tables. It selects `syscall_table_64.h` or `_32.h` using `__BITS_PER_LONG`. Integration role is build-time table composition.

## `sources/bpf-next/arch/riscv/include/asm/syscall_wrapper.h`
RISC-V syscall wrapper macros around generic `SYSCALL_DEFINE*` expansion. It maps `pt_regs` argument registers to C parameters, handles 32-bit aliasing quirks for wide args, defines compat wrappers, and exposes weak conditional syscall stubs. Integration role is syscall implementation ABI glue; study point is the RV32 alias trick to preserve register argument ordering for >word-size parameters.

## `sources/bpf-next/arch/riscv/include/asm/text-patching.h`
Public interface for instruction/text patching. It declares `patch_insn_write`, `patch_text_nosync`, `patch_text_set_nosync`, `patch_text`, and `riscv_patch_in_stop_machine`. Integration role is alternatives, runtime constants, probes, and live patch-like code mutation; risk is global because callers must manage synchronization and icache visibility correctly.

## `sources/bpf-next/arch/riscv/include/asm/thread_info.h`
Low-level per-thread metadata layout and stack sizing. It defines `THREAD_SIZE*`, `THREAD_ALIGN`, `OVERFLOW_STACK_SIZE`, `struct thread_info` fields used by entry code, `INIT_THREAD_INFO`, and RISC-V-specific TIF bits like `TIF_32BIT` and `TIF_RISCV_V_DEFER_RESTORE`. Integration role is entry/exit assembly, scheduler, and shadow call stack plumbing; risk is extreme layout sensitivity with `task_struct` offset-0 embedding.

## `sources/bpf-next/arch/riscv/include/asm/timex.h`
Cycle/timer accessors for both M-mode and S-mode kernels. It provides `get_cycles`, `get_cycles_hi`, `get_cycles64`, `random_get_entropy`, and `read_current_timer`; M-mode may read CLINT directly while S-mode reads `CSR_TIME`. Integration role is timekeeping and entropy seeding; study point is the explicit early-boot fallback when CLINT is unavailable.

## `sources/bpf-next/arch/riscv/include/asm/tlb.h`
Arch `mmu_gather` flush policy hook. `tlb_flush()` chooses full-mm vs range flush based on `fullmm`, `need_flush_all`, and `freed_tables`, then includes generic TLB teardown helpers. Integration role is batched unmap teardown; risk is correctness/performance balance in flush granularity.

## `sources/bpf-next/arch/riscv/include/asm/tlbbatch.h`
Arch payload for deferred TLB unmap batching. It currently contains only a `cpumask` inside `arch_tlbflush_unmap_batch`. Integration role is small but important state carrier for `arch_tlbbatch_*` APIs.

## `sources/bpf-next/arch/riscv/include/asm/tlbflush.h`
Public TLB flush API and local SFENCE helpers. It defines local all/page/asid flush inlines, declares full/mm/range/kernel/THP flush routines, batched unmap hooks, and exports `tlb_flush_all_threshold`. Integration role is MMU shootdown control with errata-aware `ALT_SFENCE_*` paths; risk is ASID and remote-flush behavior correctness.

## `sources/bpf-next/arch/riscv/include/asm/topology.h`
RISC-V scheduler topology hook wiring. It remaps generic arch hooks to `arch_topology` frequency/capacity functions and then includes generic topology. Integration role is scheduler invariance/topology reporting, with optional NUMA include.

## `sources/bpf-next/arch/riscv/include/asm/trace.h`
Tracepoint definitions for SBI calls and returns. It declares conditional `sbi_call` and `sbi_return` events excluding HSM traffic, and sets up the trace include path. Integration role is observability of firmware calls; risk is trace ABI stability once tools depend on event fields.

## `sources/bpf-next/arch/riscv/include/asm/uaccess.h`
Core user-memory access implementation for RISC-V. It handles pointer untagging via SUPM, SUM-bit enable/disable, scalar `get_user`/`put_user`, raw copy helpers, clear/strlen/strncpy, unsafe access macros, and unaligned fallback paths using memcpy-style helpers and exception tables. This is central to syscall, signal, and procfs/user ABI paths; major study points are explicit SUM toggling and the careful asm-goto/extable fault model, especially on RV32 64-bit-value accesses.

## `sources/bpf-next/arch/riscv/include/asm/unistd.h`
Arch syscall-selection flags and syscall-count export. It requests specific compat/stat/secretmem behaviors before including uapi `unistd.h`, then defines `NR_syscalls`. Integration role is tiny but ABI-visible build plumbing.

## `sources/bpf-next/arch/riscv/include/asm/uprobes.h`
RISC-V uprobe ABI definitions. It fixes max instruction bytes, breakpoint encoding/size depending on compressed ISA, defines `arch_uprobe_task` and `arch_uprobe`, and declares breakpoint/single-step handlers under `CONFIG_UPROBES`. Integration role is user-space instruction patch/trap support; risk is compressed-vs-uncompressed instruction sizing.

## `sources/bpf-next/arch/riscv/include/asm/usercfi.h`
User control-flow-integrity/shadow-stack interface. Under `CONFIG_RISCV_USER_CFI` it defines `cfi_state`, command-line disable modes, allocation/save/restore/lock/status helpers for shadow stack and indirect landing pads, plus global policy queries; stubs otherwise return disabled/`-EINVAL`. Integration role is prctl/task-state/signal/vDSO CFI support; study point is that backward and forward CFI state are tracked separately and partly tied to architectural status bits.

## `sources/bpf-next/arch/riscv/include/asm/vdso.h`
VDSO boundary declarations and symbol-offset helpers. It exposes page count, generated offset headers, native/compat VDSO start/end symbols, and `VDSO_SYMBOL` logic that selects CFI vs non-CFI offsets when user CFI and ZIMOP are present. Integration role is userland fast-path symbol lookup; risk is generated-offset coupling.

## `sources/bpf-next/arch/riscv/include/asm/vdso/arch_data.h`
Architecture-specific VDSO data-page extension for hwprobe caching. `vdso_arch_data` stores per-key “all CPUs” hwprobe answers, a homogeneous-CPU flag, and a readiness flag. Integration role is fast userland capability queries without syscalls.

## `sources/bpf-next/arch/riscv/include/asm/vdso/clocksource.h`
Minimal VDSO clocksource mode definition. It declares `VDSO_ARCH_CLOCKMODES` as `VDSO_CLOCKMODE_ARCHTIMER`. Integration role is generic VDSO time code specialization.

## `sources/bpf-next/arch/riscv/include/asm/vdso/getrandom.h`
Inline VDSO fallback syscall wrapper for `getrandom`. It issues `ecall` with `a0`/`a1`/`a2`/`a7` register assignments and returns the raw result. Integration role is user-space fallback path when no pure-VDSO implementation is possible.

## `sources/bpf-next/arch/riscv/include/asm/vdso/gettimeofday.h`
VDSO time fallback syscall wrappers plus hardware counter read. It provides inline `gettimeofday_fallback`, `clock_gettime_fallback`, `clock_getres_fallback` under generic vsyscall support, and `__arch_get_hw_counter()` implemented as `csr_read(CSR_TIME)`. Study note: unlike some archs, no surrounding fences are used because reading TIME may trap to M-mode.

## `sources/bpf-next/arch/riscv/include/asm/vdso/processor.h`
VDSO-side `cpu_relax()` implementation. It optionally induces a divide-by-zero stall when `__riscv_muldiv` exists, then uses `ALT_RISCV_PAUSE()` and a compiler barrier. Integration role is userspace spin-wait behavior with errata/extension-aware pause instruction substitution.

## `sources/bpf-next/arch/riscv/include/asm/vdso/vsyscall.h`
Thin wrapper around generic VDSO/vsyscall support after including `vdso/datapage.h`. Integration role is namespace hookup only.

## `sources/bpf-next/arch/riscv/include/asm/vector.h`
Main RISC-V vector ISA state-management header. It defines feature detection (`has_vector`, `has_xtheadvector*`), status-bit manipulation helpers, CSR save/restore, full vector register save/restore/discard sequences for standard and T-Head encodings, preemptible-kernel-vector bookkeeping, context-switch integration, allocation/setup hooks, and no-op stubs when vector is absent. This is central to task state, traps, scheduler, and kernel-mode vector use; risks are high because it mixes ISA-version quirks, vendor extensions, lazy restore, and preemptible context ownership rules.

## `sources/bpf-next/arch/riscv/include/asm/vendor_extensions.h`
Generic vendor-extension registry and query helpers. It defines bitmap container types, per-vendor extension tables, alternative-space encoding offset `RISCV_VENDOR_EXT_ALTERNATIVES_BASE`, and likely/unlikely accessors for all-CPU or per-CPU queries. Integration role is the bridge between parsed vendor ISA data and alternative/runtime feature tests; study point is the deliberate offsetting so vendor extensions do not collide with errata keys.

## `sources/bpf-next/arch/riscv/include/asm/vendor_extensions/andes.h`
Andes-specific vendor-extension key declarations. It defines `RISCV_ISA_VENDOR_EXT_XANDESPMU`, caps Andes keys at 32, and exports the Andes extension data list. Integration role is vendor-specific feature registration for hwprobe/alternatives.

## `sources/bpf-next/arch/riscv/include/asm/vendor_extensions/mips.h`
MIPS vendor-extension declarations plus encoded hint instructions. It defines `RISCV_ISA_VENDOR_EXT_XMIPSEXECTL`, exports the MIPS vendor extension list, and publishes raw instruction encodings `MIPS_PAUSE`, `MIPS_EHB`, `MIPS_IHB`. Integration role is vendor-specific feature probing and instruction emission; risk is that these are hint-encoding conventions, not generic ISA instructions.

## `sources/bpf-next/arch/riscv/include/asm/vendor_extensions/mips_hwprobe.h`
MIPS vendor hwprobe hook declaration/stub. If the config is enabled it declares `hwprobe_isa_vendor_ext_mips_0`, otherwise it zeroes `pair->value`. Integration role is userspace capability reporting.

## `sources/bpf-next/arch/riscv/include/asm/vendor_extensions/sifive.h`
SiFive-specific vendor-extension key declarations. It defines four `XSFV*` extension IDs and exports `riscv_isa_vendor_ext_list_sifive`. Integration role is static registry only.

## `sources/bpf-next/arch/riscv/include/asm/vendor_extensions/sifive_hwprobe.h`
SiFive vendor hwprobe declaration/stub. Same pattern as other vendor hwprobe headers: real function when enabled, zero-valued fallback otherwise. Integration role is hwprobe exposure of SiFive-only extensions.

## `sources/bpf-next/arch/riscv/include/asm/vendor_extensions/thead.h`
T-Head vendor-extension declarations and instruction-encoding helpers. It defines `XTHEADVECTOR`, exports the T-Head list, optionally declares `disable_xtheadvector()`, and hardcodes vector-0.7.1 encodings like `THEAD_VSETVLI_T4X0E8M8D1`, `THEAD_VSB_*`, and `THEAD_VLB_*`. Integration role is crucial for nonstandard vector support in `vector.h`; study point is that this header exists specifically because standard encodings/toolchain output are not fully compatible.

## `sources/bpf-next/arch/riscv/include/asm/vendor_extensions/thead_hwprobe.h`
T-Head vendor hwprobe declaration/stub. It exposes `hwprobe_isa_vendor_ext_thead_0` or a zeroing fallback. Integration role is userspace discovery for T-Head features.

## `sources/bpf-next/arch/riscv/include/asm/vendor_extensions/vendor_hwprobe.h`
Macros to aggregate vendor-extension support across CPU masks into hwprobe output. `VENDOR_EXT_KEY` updates `pair->value`/`missing`, and `VENDOR_EXTENSION_SUPPORTED` intersects support across selected CPUs. Integration role is shared implementation scaffolding for per-vendor hwprobe files; study point is the “supported everywhere in mask” semantics.

## `sources/bpf-next/arch/riscv/include/asm/vendorid_list.h`
Static numeric vendor ID list. It defines Andes, Microchip, MIPS, SiFive, and T-Head IDs. Integration role is errata/vendor-feature dispatch keys.

## `sources/bpf-next/arch/riscv/include/asm/vermagic.h`
Module vermagic arch tag. It sets `MODULE_ARCH_VERMAGIC` to `"riscv"`. Small but part of module ABI/version matching.

## `sources/bpf-next/arch/riscv/include/asm/vmalloc.h`
Huge-vmap capability helpers. Under `CONFIG_HAVE_ARCH_HUGE_VMAP` it exports runtime `pgtable_l4_enabled`/`pgtable_l5_enabled`, fixes `IOREMAP_MAX_ORDER=PUD_SHIFT`, and reports PUD support only when 4- or 5-level paging is active while PMD support is always true. Integration role is huge-vmap/ioremap capability negotiation.

## `sources/bpf-next/arch/riscv/include/asm/word-at-a-time.h`
Word-at-a-time string-scan primitives. It defines zero-byte detection masks, `find_zero`, and optional `load_unaligned_zeropad()` that uses an extable-backed unaligned load from kernel memory. Integration role is optimized string/memory scanning; study point is fault-tolerant page-crossing unaligned loads.

## `sources/bpf-next/arch/riscv/include/uapi/asm/Kbuild`
UAPI build manifest for syscall headers. It marks `unistd_32.h` and `unistd_64.h` as generated syscall headers to export. Integration role is userspace header packaging.

## `sources/bpf-next/arch/riscv/include/uapi/asm/auxvec.h`
RISC-V userspace auxv constants. It defines `AT_SYSINFO_EHDR`, cache-info auxvec slots, `AT_VECTOR_SIZE_ARCH=10`, and `AT_MINSIGSTKSZ=51`. Integration role is ELF process startup ABI; cache geometry semantics are documented in comments.

## `sources/bpf-next/arch/riscv/include/uapi/asm/bitsperlong.h`
Userspace bit-width selection header. It defines `__BITS_PER_LONG` from pointer size and includes generic bitsperlong definitions. Integration role is foundational UAPI width selection.

## `sources/bpf-next/arch/riscv/include/uapi/asm/bpf_perf_event.h`
BPF perf-event register ABI alias. It includes `asm/ptrace.h` and typedefs `bpf_user_pt_regs_t` to `user_regs_struct`. Integration role is BPF/userspace register snapshot interoperability.

## `sources/bpf-next/arch/riscv/include/uapi/asm/byteorder.h`
Userspace byte order declaration. It includes little-endian generic byteorder. Integration role is simple ABI statement that RISC-V Linux here is little-endian.

## `sources/bpf-next/arch/riscv/include/uapi/asm/elf.h`
RISC-V ELF UAPI definitions. It binds ELF general/FP register set types to ptrace structures and enumerates RISC-V relocation types, including dynamic linker and static/toolchain relocations. Integration role is core ELF ABI for loaders, debuggers, and toolchains; study note is that `elf_fpregset_t` assumes Linux saves state according to the running ISA.

## `sources/bpf-next/arch/riscv/include/uapi/asm/hwcap.h`
Compat HWCAP bit assignments for ISA letters. It defines bit positions for I/M/A/F/D/C/V. Integration role is userspace capability ABI for older-style hwcap exposure.

## `sources/bpf-next/arch/riscv/include/uapi/asm/hwprobe.h`
Primary userspace hardware-probing ABI. It defines `struct riscv_hwprobe`, key IDs, large bitmaps for standard extensions and performance characteristics, vendor-specific keys, and the `RISCV_HWPROBE_WHICH_CPUS` flag. Integration role is modern capability discovery; risk is ABI permanence because keys/bit assignments are userspace-facing.

## `sources/bpf-next/arch/riscv/include/uapi/asm/kvm.h`
RISC-V KVM userspace ABI. It defines register structures, ISA/SBI extension ID enums, timer/AIA/device-control structs and register encodings, and device attribute constants for AIA/APLIC/IMSIC virtualization. Integration role is the virtualization userspace API surface; study point is that many enums intentionally differ from host internal extension numbering.

## `sources/bpf-next/arch/riscv/include/uapi/asm/perf_regs.h`
Perf register enumeration for RISC-V. It lists PC and all GPRs through `PERF_REG_RISCV_MAX`. Integration role is perf callchain/register sampling ABI.

## `sources/bpf-next/arch/riscv/include/uapi/asm/ptrace.h`
Userspace ptrace/core-dump ABI. It defines `user_regs_struct`, FP/vector state layouts, extensible context headers, maximum vector length, and user-CFI ptrace state bits/structures. Integration role is debugger, signal-frame, and core-dump ABI; risk/study point is the extensible sigcontext design, especially for vector and CFI state.

## `sources/bpf-next/arch/riscv/include/uapi/asm/setup.h`
Userspace-visible setup constant `COMMAND_LINE_SIZE=2048`. Small kernel/userspace ABI definition for boot parameter buffers.

## `sources/bpf-next/arch/riscv/include/uapi/asm/sigcontext.h`
Signal-context ABI definitions. It declares magic numbers for vector and ZICFISS extension records, `struct __sc_riscv_v_state`, and `struct sigcontext` containing GPRs plus FP-or-extension union. Integration role is signal delivery/return ABI with forward-extensible extension records.

## `sources/bpf-next/arch/riscv/include/uapi/asm/ucontext.h`
Userspace `ucontext` layout. It contains flags, link, stack, sigmask plus reserved expansion padding, ending in `sigcontext` for future extensibility. Integration role is signal/`getcontext`-style ABI; study point is the explicit design choice to reserve space before `uc_mcontext`.

## `sources/bpf-next/arch/riscv/include/uapi/asm/unistd.h`
Userspace width switch for syscall number headers. It includes `bitsperlong.h` and selects `unistd_64.h` or `_32.h`. Integration role is exported syscall-number ABI selection.

## `sources/bpf-next/arch/riscv/include/uapi/asm/vendor/mips.h`
Userspace hwprobe bit definition for MIPS vendor extension `XMIPSEXECTL`. Integration role is vendor-specific capability ABI.

## `sources/bpf-next/arch/riscv/include/uapi/asm/vendor/sifive.h`
Userspace hwprobe bits for four SiFive vendor extensions. Integration role is userspace vendor capability reporting.

## `sources/bpf-next/arch/riscv/include/uapi/asm/vendor/thead.h`
Userspace hwprobe bit for `XTHEADVECTOR`. Integration role is vendor capability ABI, matching kernel-side T-Head vector detection.

## `sources/bpf-next/arch/riscv/kernel/Makefile`
Build graph for the RISC-V kernel subdirectory. It sets special CFLAGS/AFLAGS/KASAN/FTRACE/FORTIFY handling for early alternative/cpufeature/SBI files, lists all built objects by config gate, and wires major subsystems such as VDSO, vector, SBI, compat, PM, KVM-adjacent pieces, and vendor extensions. Study point: `alternative.o`, `cpufeature.o`, and `sbi_ecall.o` are intentionally built `-mcmodel=medany` and optionally `-fno-pie` for MMU-off early patching constraints.

## `sources/bpf-next/arch/riscv/kernel/acpi.c`
RISC-V ACPI boot enablement and table mapping layer. It parses `acpi=` early params, sanity-checks FADT for ACPI 6.6+ and HW-reduced mode, chooses DT vs ACPI boot path, caches MADT RINTC entries, provides ACPI table map/unmap and `acpi_os_ioremap`, exports raw PCI config-space accessors, and resolves CPU UID from cached RINTC data. Dependencies include EFI, memblock, PCI, serial/earlycon, and MADT/SPCR/BGRT parsing; main risk is boot-path sensitivity around EFI memory attributes and the explicit refusal to map kernel-owned memory as ACPI I/O.

## `sources/bpf-next/arch/riscv/kernel/acpi_numa.c`
RISC-V ACPI NUMA SRAT parsing. It keeps an early CPU→node map, maps SRAT RINTC affinity entries to logical CPUs via `acpi_get_cpu_uid`, logs PXM→hartid→node mappings, and initializes node presence via `acpi_numa_rintc_affinity_init`. Integration role is ACPI-based NUMA topology setup; study point is that MADT CPU discovery and SRAT NUMA mapping are intentionally separate passes.

## `sources/bpf-next/arch/riscv/kernel/alternative.c`
Runtime instruction-alternative application for boot, modules, and VDSO. It gathers vendor/manufacturer IDs via CSR or SBI, dispatches to cpufeature and vendor errata patch functions, adjusts relocated `jal` and `auipc+jalr` immediates inside copied alternative blocks, and applies `.alternative` sections from kernel and VDSO. Dependencies include text patching, section lookup, VDSO ELF metadata, SBI, and vendor errata hooks; high-risk area is relocation fixup correctness because alternative code moves relative to original call sites.

## `sources/bpf-next/arch/riscv/kernel/asm-offsets.c`
Generated-offset producer for assembly code. It emits offsets for task/thread/FPU state, `pt_regs`, suspend/hibernate, KVM host/guest context, stack frames, ftrace register frames, and selected SBI constants using `OFFSET`/`DEFINE`. Integration role is the canonical bridge from C struct layout to assembly; risk is layout drift, especially for entry, context switch, suspend, and KVM assembly consumers.
