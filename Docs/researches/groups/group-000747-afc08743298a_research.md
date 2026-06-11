## `sources/bpf-next/arch/loongarch/include/asm/asm.h`
Assembler portability layer for LoongArch low-level code. It defines width-sensitive opcode aliases (`REG_*`, `INT_*`, `LONG_*`, `PTR_*`), optional prefetch wrappers (`PREF`, `PREFX`), stack alignment, and `_ASM_NOKPROBE` section emission gated by `CONFIG_CPU_HAS_PREFETCH`, `CONFIG_KPROBES`, and 32/64-bit size macros. This is a foundational include for `.S` code; the main risk is silent misassembly if type-size/config assumptions diverge from the actual ABI.

## `sources/bpf-next/arch/loongarch/include/asm/asmmacro.h`
Large macro library for context save/restore and vector/FPU state management in assembly. Key pieces are `cpu_save_nonscratch`, `fpu_*`, `lsx_*`, `lasx_*`, `la_abs`, and the 32/64-bit `TASK_STRUCT_OFFSET`; it depends on thread offsets, register-name headers, and ISA feature config such as `CONFIG_CPU_HAS_LBT`. Integration role is trap/context-switch/FP save paths; study the ordering constraints in CSR/FCC/FPR saves and note the fragility around hard-coded offsets and scratch-register usage.

## `sources/bpf-next/arch/loongarch/include/asm/atomic-amo.h`
Implements `arch_atomic_*` and `arch_atomic64_*` using LoongArch AMO instructions when `CONFIG_CPU_HAS_AMO` is enabled. Macro families generate add/sub/and/or/xor plus fetch/return variants, with `_db` suffixed AMOs providing ordered forms and relaxed aliases exposed through `#define` renames. This is the fast-path atomic backend; the main study point is memory-order mapping, and the main risk is assuming all aliases differ semantically when several acquire/release names map to the same implementation.

## `sources/bpf-next/arch/loongarch/include/asm/atomic-llsc.h`
Fallback atomic backend built from `ll.w`/`sc.w` retry loops. It only provides relaxed 32-bit operations, explicitly errors out for `CONFIG_64BIT`, and relies on macro generation for add/sub/bitwise fetch ops. Integration is the no-AMO architecture path; study the retry structure and note that higher-level ordering must come from wrappers/barriers, not this file.

## `sources/bpf-next/arch/loongarch/include/asm/atomic.h`
Top-level selector between AMO and LLSC atomics plus a few non-generated helpers. It includes `atomic-amo.h` or `atomic-llsc.h`, defines size-dependent instruction mnemonics (`__LL`, `__SC`, `__AMADD`, etc.), and implements `arch_atomic*_fetch_add_unless` and `*_sub_if_positive`. Integration role is the arch atomic API surface; important risk is that these mixed helpers always use LL/SC sequences and depend on `__WEAK_LLSC_MB` for SMP semantics.

## `sources/bpf-next/arch/loongarch/include/asm/barrier.h`
Defines LoongArch `dbar` hint encodings and all core memory-barrier primitives. Important symbols are `DBAR`, completion/ordering hint constants, `mb/rmb/wmb`, SMP barriers, `__WEAK_LLSC_MB`, speculation helper `array_index_mask_nospec`, and `__smp_store_mb` with AMO swap special-casing for 4/8-byte stores. This is central to ordering semantics across atomics, futexes, and IRQ code; study byte-size fallbacks carefully because only 4/8-byte stores get atomic swap barriers.

## `sources/bpf-next/arch/loongarch/include/asm/bitops.h`
Architecture glue for bitops, mostly selecting generic implementations. The main config fork is `CONFIG_32BIT_REDUCED`, which swaps builtin ffs/fls helpers for generic ones, while atomic/non-atomic/lock/ext2 helpers come from asm-generic. Integration role is lightweight: it mainly establishes which generic primitives are valid for this arch, so study which operations are truly arch-specific versus inherited.

## `sources/bpf-next/arch/loongarch/include/asm/bitrev.h`
Tiny header exposing hardware bit-reversal helpers. `__arch_bitrev32`, `__arch_bitrev16`, and `__arch_bitrev8` wrap `bitrev.w`/`bitrev.4b`, with 16-bit reversal composed via `__swab16`. This integrates into generic bit-reversal code paths; the notable study point is the explicit byte-swap for 16-bit semantics.

## `sources/bpf-next/arch/loongarch/include/asm/bootinfo.h`
Declares boot-time platform metadata and initialization hooks. Important pieces are `loongson_board_info`, `loongson_system_configuration`, firmware argument globals, EFI table pointer, and `io_master()` over the `cores_io_master` bitmap. It integrates early boot/platform setup with topology reporting; the main risk is dependence on externally populated globals and bitmap sizing via `NR_CPUS`/`BITS_PER_LONG`.

## `sources/bpf-next/arch/loongarch/include/asm/branch.h`
Minimal helper header for exception return PCs. `exception_era()` reads `regs->csr_era`, and `compute_return_era()` advances it by 4 bytes, reflecting fixed-width instruction size. Integration is exception/single-step logic; study note is that this assumes normal 4-byte instruction flow.

## `sources/bpf-next/arch/loongarch/include/asm/bug.h`
Architecture BUG/WARN encoding for trap-based faulting and optional bug tables. Key macros are `ASM_BUG_FLAGS`, `BUG`, `__WARN_FLAGS`, verbose location emission under `CONFIG_DEBUG_BUGVERBOSE`, and `__bug_table` population under `CONFIG_GENERIC_BUG`. This ties break instructions to objtool/instrumentation and generic bug handling; main risk is section layout sensitivity and inline-asm correctness.

## `sources/bpf-next/arch/loongarch/include/asm/cache.h`
Small cache-geometry and alignment header. It exports `L1_CACHE_SHIFT/BYTES`, `ARCH_DMA_MINALIGN`, and `__read_mostly`. Integration is broad but passive; the only real study point is that DMA minimum alignment is fixed at 16 regardless of L1 line size.

## `sources/bpf-next/arch/loongarch/include/asm/cacheflush.h`
Defines cache and icache flush semantics for LoongArch. It exposes cache-property helpers over `struct cache_desc`, reports last-level line size from `boot_cpu_data`, makes most high-level flush hooks no-ops, and uses `ibar 0` for instruction hazard handling because I/D coherency is hardware-maintained. Integration spans text patching and MM/cache APIs; notable risk is `cpu_last_level_cache_line_size()` assuming at least one cache leaf is present.

## `sources/bpf-next/arch/loongarch/include/asm/cacheops.h`
Enumerates cache operation encodings for `cacop`. It defines leaf IDs, invalidate/writeback classes, and precomposed per-leaf op constants such as `Index_Writeback_Inv_LEAF*`. This is a pure ABI/tooling constants header consumed by cache maintenance code; study it together with `cacheflush.h`.

## `sources/bpf-next/arch/loongarch/include/asm/checksum.h`
Provides optimized checksum helpers for 64-bit LoongArch. `csum_fold` uses rotate-and-fold on a 32-bit partial sum, `ip_fast_csum` accumulates IP headers with a 128-bit initial load, and `csum_ipv6_magic`/`do_csum` are declared externally. Integration is networking fast paths; the main study point is that these arch overrides only exist under `CONFIG_64BIT`.

## `sources/bpf-next/arch/loongarch/include/asm/clocksource.h`
Thin forwarding header to VDSO clocksource definitions. Its only role is exposing `asm/vdso/clocksource.h` under the normal arch include path. No local logic; study the VDSO header for actual behavior.

## `sources/bpf-next/arch/loongarch/include/asm/cmpxchg.h`
Core exchange and compare-exchange implementation using AMO or LL/SC. Important symbols are `arch_xchg`, `arch_cmpxchg[_local]`, small-size emulation via aligned 32-bit words, 64-bit helpers, and optional 128-bit `sc.q` support under `CONFIG_AS_HAS_SCQ_EXTENSION`. This is foundational for atomics/local counters/futexes; major risks are subtle memory semantics and a visible code smell: `__xchg_llsc_asm` hardcodes `ll.w/sc.w`, which looks unsafe for the 64-bit non-AMO path.

## `sources/bpf-next/arch/loongarch/include/asm/cpu-features.h`
Convenience predicates over runtime CPU capability structures. It maps `cpu_data[0]` option bits and ISA level into `cpu_has_*`, `cpu_opt()`, and address-width helpers like `cpu_vabits`/`cpu_pabits`. Integration is pervasive feature gating; a study note is that the file assumes CPU0 is a superset on SMP, and `cpu_has_pmp`/`cpu_has_perf` intentionally alias the same option bit.

## `sources/bpf-next/arch/loongarch/include/asm/cpu-info.h`
Defines `struct cpuinfo_loongarch` and cache-descriptor metadata. Key fields include options, ISA level, TLB/cache geometry, topology (`core`, `package`, `global_id`), address widths, watchpoint counts, and per-CPU alignment to `SMP_CACHE_BYTES`; helpers expose sibling detection and ASID mask access. This is the runtime hardware-description backbone; study it alongside `cpu-features.h` and cache headers.

## `sources/bpf-next/arch/loongarch/include/asm/cpu.h`
Raw architectural CPU identification and feature-bit definitions. It encodes PRID company/series/product masks, maps IDs to core names via `id_to_core_name()`, defines ISA-level flags, and assigns numbered feature bits that later become `LOONGARCH_CPU_*` masks. Integration role is as the canonical feature namespace; risks are mostly ABI drift if hardware specs change.

## `sources/bpf-next/arch/loongarch/include/asm/cpufeature.h`
Module-loader-facing CPU feature helpers built on ELF HWCAP state. `MAX_CPU_FEATURES`, `cpu_feature(x)`, and `cpu_have_feature()` translate `HWCAP_*` bits from `elf_hwcap` for runtime matching. This integrates user-visible hwcap with module feature checks; study note is that it is separate from kernel-internal `cpu_has_*` feature bits.

## `sources/bpf-next/arch/loongarch/include/asm/crash_reserve.h`
Crash-kernel reservation constraints. It fixes `CRASH_ALIGN` at 2 MiB, caps low crash addresses at 4 GiB, and sets high limit from `memblock_end_of_DRAM()`. Integration is kdump/kexec memory planning; study note is the asymmetric low/high bound handling.

## `sources/bpf-next/arch/loongarch/include/asm/delay.h`
Declares arch delay backends and computes the safe `MAX_UDELAY_MS`. It exposes `__delay`, `__ndelay`, `__udelay`, simple macros `ndelay/udelay`, and bounds derived from `HZ`. This is standard timing glue; the key risk is overflow prevention driving the exported limit.

## `sources/bpf-next/arch/loongarch/include/asm/dma.h`
Minimal DMA-address limit header. It defines `MAX_DMA_ADDRESS` as `PAGE_OFFSET` and `MAX_DMA32_PFN` as the 32-bit PFN ceiling. Integration is straightforward DMA API plumbing.

## `sources/bpf-next/arch/loongarch/include/asm/dmi.h`
LoongArch DMI remap/allocation helpers using direct-mapped cached addresses. `dmi_remap()` converts physical to cached virtual with `TO_CACHE`, `dmi_unmap()` is a no-op, and `dmi_alloc()` uses `memblock_alloc`. Integration is early firmware-table access; the study point is that remap here is not page-table-based.

## `sources/bpf-next/arch/loongarch/include/asm/efi.h`
Architecture EFI hooks and address policy. It declares init/runtime helpers, framebuffer setup, virtual-call no-op wrappers, alignment constants, and preferred image/load offsets such as `EFI_RT_VIRTUAL_OFFSET` and `EFI_KIMG_PREFERRED_ADDRESS`. Integration is EFI boot/runtime setup; study the relationship to DMW windows and 2 MiB kernel alignment.

## `sources/bpf-next/arch/loongarch/include/asm/elf.h`
Main LoongArch ELF ABI header. It defines ABI flag values, the full relocation namespace, regset/core-dump layouts, arch checks for 32/64-bit binaries, personality/VDSO setup, HWCAP/platform exposure, and ELF auxvec additions via `AT_SYSINFO_EHDR`. Integration spans exec, core dumps, module loading, and dynamic linking; the study priority is the split between ABI constants and runtime policy (`SET_PERSONALITY2`, `arch_check_elf`, `arch_setup_additional_pages`).

## `sources/bpf-next/arch/loongarch/include/asm/entry-common.h`
Very small entry glue header. It only includes `asm/stacktrace.h` so common entry code can use `on_thread_stack()`. Integration role is dependency shaping for entry code.

## `sources/bpf-next/arch/loongarch/include/asm/exception.h`
Declares exception vectors, C handlers, and IRQ/fault entry points. It covers architectural traps (`do_ade`, `do_fpu`, `do_lsx`, `do_syscall`, etc.), raw assembly handlers (`handle_*`), page fault handling, and the exported `exception_table`. This is a central contract between assembly entry and C exception code; study it with `branch.h`, `extable.h`, and `fpu.h`.

## `sources/bpf-next/arch/loongarch/include/asm/exec.h`
Single-purpose exec helper declaration. It exposes `arch_align_stack()` for exec-time stack alignment. Integration is with process startup and ELF loading.

## `sources/bpf-next/arch/loongarch/include/asm/extable.h`
Defines the LoongArch exception-table entry format and fixup helpers. Entries use relative offsets plus `type/data`, `ARCH_HAS_RELATIVE_EXTABLE` is advertised, and `ex_handler_bpf()` is conditionally available under `CONFIG_BPF_JIT`. Integration is fault fixup for copy/user access and JITed code; study note is that fixup swapping must preserve relative offsets correctly.

## `sources/bpf-next/arch/loongarch/include/asm/fixmap.h`
Compile-time fixed mapping layout for this architecture. It defines the `fixed_addresses` enum, optional highmem kmap window, early console slot, range calculations, `FIXMAP_PAGE_IO`, and `fixrange_init()`. Integration is early MM setup and highmem support; the main study point is how `FIXADDR_TOP` from generic MM interacts with these arch slots.

## `sources/bpf-next/arch/loongarch/include/asm/fpregdef.h`
Assembler register aliases for floating-point code. It maps ABI names (`fa*`, `ft*`, `fs*`) to `$f*` registers and works around binutils limitations by aliasing `fcsr*` to GPR names when `CONFIG_AS_HAS_FCSR_CLASS` is absent. Integration is all assembly FPU code; the important risk is assembler-version sensitivity.

## `sources/bpf-next/arch/loongarch/include/asm/fprobe.h`
Opt-out header for compact fprobe header encoding. It explicitly `#undef`s `ARCH_DEFINE_ENCODE_FPROBE_HEADER` because LoongArch kernel object addresses do not have enough fixed high bits for that scheme. Integration is with generic fprobe infrastructure.

## `sources/bpf-next/arch/loongarch/include/asm/fpu.h`
High-level FPU/LSX/LASX ownership and save/restore management. It declares assembly backends, exposes ownership/enable checks, handles thread flags (`TIF_USEDFPU`, `TIF_USEDSIMD`, live-context flags), and provides inline transitions such as `own_fpu()`, `lose_fpu()`, `save_fpu_regs()`, `enable_lsx()`, and `enable_lasx()`. This is a critical context-switch/trap subsystem; main risks are preemption/ownership races and the split between compile-time feature configs and runtime `cpu_has_*` checks.

## `sources/bpf-next/arch/loongarch/include/asm/ftrace.h`
Architecture hooks for function tracing. It defines PLT slots, `MCOUNT_INSN_SIZE`, dynamic-ftrace init/call adjustment, register extraction for ftrace-with-args, graph tracing entry, and direct-call register placement through `t1` (`regs[13]`). Integration is with generic ftrace/kprobe tooling; study note is that register layout assumptions come from `pt_regs`.

## `sources/bpf-next/arch/loongarch/include/asm/futex.h`
Implements futex atomic ops on user memory with LL/SC and exception-table fixups. `arch_futex_atomic_op_inuser()` supports `SET/ADD/OR/ANDN/XOR`, and `futex_atomic_cmpxchg_inatomic()` performs checked user cmpxchg with `access_ok`, pagefault disable, and `_ASM_EXTABLE_UACCESS_ERR`. Integration is futex fast paths; the key study point is fault recovery through extables rather than explicit branches.

## `sources/bpf-next/arch/loongarch/include/asm/gpr-num.h`
Provides assembler-time and inline-asm string definitions for mapping GPR ABI names to numeric register IDs. It covers raw `$rN` names plus ABI aliases (`$ra`, `$sp`, `$a*`, `$t*`, `$s*`, `$fp`). Integration is macro metaprogramming for assembly and embedded asm blocks.

## `sources/bpf-next/arch/loongarch/include/asm/hardirq.h`
Defines per-CPU IRQ statistics state and IPI message types. `irq_cpustat_t` holds IRQ numbers, softirq pending bits, and an aligned `atomic_t message`; `NR_IPI` and `enum ipi_msg_type` describe the inter-CPU message set. Integration is low-level IRQ accounting and SMP IPI handling.

## `sources/bpf-next/arch/loongarch/include/asm/highmem.h`
Highmem mapping support for 32-bit/highmem configurations. It declares `pkmap_page_table`, PKMAP geometry macros, TLB flush hooks after local kmap map/unmap, and leaves `flush_cache_kmaps()` as a no-op. Integration is temporary page mapping; study it with `fixmap.h` and local TLB helpers.

## `sources/bpf-next/arch/loongarch/include/asm/hugetlb.h`
Architecture hugepage PTE helpers. It provides clear/get-and-clear/flush/set-access routines, tests `huge_pte_none()`, and uses `invalid_pte_table` as the cleared representation. Integration is hugetlb MM handling; important study note is that huge-PTE invalidation is encoded as a pointer-like sentinel, not just zero.

## `sources/bpf-next/arch/loongarch/include/asm/hw_breakpoint.h`
Defines hardware breakpoint/watchpoint state and CSR accessor conventions. Important symbols are `arch_hw_breakpoint_ctrl`, breakpoint type/length encodings, CSR virtual numbering, `LOONGARCH_CSR_WATCH_{READ,WRITE}` macros, and helpers like `encode_ctrl_reg()` plus `get_num_brps()/get_num_wrps()`. Integration is perf/ptrace watchpoint support; the file warns implicitly that changing max slot counts requires matching accessor updates.

## `sources/bpf-next/arch/loongarch/include/asm/hw_irq.h`
Small IRQ-architecture policy header. It exports `irq_err_count` and sets `ARCH_IRQ_INIT_FLAGS` to `IRQ_NOPROBE`. Integration is generic IRQ subsystem wiring.

## `sources/bpf-next/arch/loongarch/include/asm/idle.h`
Declares the architecture idle entry point `__arch_cpu_idle()`. Integration is CPU idle loop assembly/C glue.

## `sources/bpf-next/arch/loongarch/include/asm/image.h`
Defines the in-image LoongArch EFI/PE header structure. `struct loongarch_image_header` contains DOS signature bytes, entry/asize/text offset, and PE header offset; `loongarch_header_check_dos_sig()` validates optional `MZ`. Integration is boot image parsing/tooling; study note is that fields are documented as little-endian layout, so consumers must not reinterpret loosely.

## `sources/bpf-next/arch/loongarch/include/asm/inst.h`
Large instruction-encoding and instruction-simulation support header. It enumerates many opcode spaces, defines bitfield structs for instruction formats, the `union loongarch_instruction`, predicates for break/PC/branch/stack patterns, emission helpers (`emit_*`/`larch_insn_gen_*`), and declarations for patching/simulation/unaligned emulation. Integration is kprobes, ftrace, text patching, trap emulation, and KVM; the main risks are bitfield-layout dependence and caller responsibility for immediate-range validation.

## `sources/bpf-next/arch/loongarch/include/asm/io.h`
Architecture MMIO mapping and I/O helpers. `ioremap_prot()` maps physical addresses directly into cached/uncached/writecombine segments based on `_CACHE_MASK`, `ioremap_wc/cache` are convenience wrappers, KFENCE overrides `virt_to_phys`/`phys_to_virt`, and validity-range hooks are declared. Integration is bus/device access; the key study point is that remaps are often segment aliases, so `iounmap()` is a no-op.

## `sources/bpf-next/arch/loongarch/include/asm/irq.h`
Primary IRQ topology and numbering header. It defines IRQ stack layout helpers, vector-space layout (`NR_VECTORS`, AVEC masks/shifts), ACPI/PCH/MSI grouping, legacy/global IRQ number ranges, and `get_percpu_irq()` via an IRQ domain lookup on `cpuintc_handle`. Integration spans platform interrupt-controller setup and per-CPU IRQ mapping; study the many fixed numbering assumptions before changing controllers.

## `sources/bpf-next/arch/loongarch/include/asm/irq_regs.h`
Provides per-thread current IRQ register tracking. `get_irq_regs()` and `set_irq_regs()` read/write `current_thread_info()->regs`, advertising `ARCH_HAS_OWN_IRQ_REGS`. Integration is generic IRQ tracing/debugging.

## `sources/bpf-next/arch/loongarch/include/asm/irq_work.h`
Single helper for deciding whether irq_work can use a self-interrupt. It returns true only on SMP with `LOONGARCH_CPU_CSRIPI` support. Integration is generic irq_work wakeup policy.

## `sources/bpf-next/arch/loongarch/include/asm/irqflags.h`
Implements local interrupt enable/disable/save/restore using CSR `CRMD.IE`. All operations are done with `csrxchg`/`csrrd`, and `arch_irqs_disabled*()` inspect the saved flag bit. Integration is core locking/irq code; study note is the explicit use of `t0` as the mask register in inline asm.

## `sources/bpf-next/arch/loongarch/include/asm/jump_label.h`
Architecture static-key/jump-label implementation. It defines jump-table entry assembly with relative offsets, a fixed 4-byte NOP size, `JUMP_LABEL_TYPE` by word size, and inline `arch_static_branch*()` asm-goto helpers; the macro is also shared with Rust. Integration is runtime code patching for static keys; alignment via `PTRLOG` is an important ABI detail.

## `sources/bpf-next/arch/loongarch/include/asm/kasan.h`
Describes LoongArch KASAN shadow mapping layout. It partitions cached/uncached/writecombine direct-map segments plus vmalloc into shadow regions, computes `KASAN_SHADOW_*` offsets/sizes, declares conversion helpers, and exposes early shadow page/init entry points. Integration is MM sanitization; the main study point is segment-aware shadow translation rather than a single linear mapping rule.

## `sources/bpf-next/arch/loongarch/include/asm/kdebug.h`
Tiny architecture die-reason enum for debugging notifiers. `enum die_val` distinguishes oops, reserved-instruction, FP/SIMD, and trap events. Integration is low-level exception notification paths.

## `sources/bpf-next/arch/loongarch/include/asm/kexec.h`
Defines LoongArch kexec/kdump architecture policy and state. It sets all kexec memory limits to `-1UL`, describes control-page sizing, provides `crash_setup_regs()`, defines `kimage_arch` EFI/cmdline/system-table payload, and declares relocation/kexec entry artifacts. Integration is crash reboot and file-based kexec loading; study it with EFI/image headers.

## `sources/bpf-next/arch/loongarch/include/asm/kfence.h`
LoongArch-specific KFENCE pool remap and guard-page toggling. `arch_kfence_init_pool()` remaps the pool into a VM area and rewrites `page_address()` aliases, while `kfence_protect_page()` flips `_PAGE_VALID|_PAGE_PRESENT` and flushes a local TLB entry. Integration is memory debugging; the risky part is direct PTE surgery plus TLB maintenance.

## `sources/bpf-next/arch/loongarch/include/asm/kgdb.h`
KGDB register layout and breakpoint ABI. It defines GDB-visible register numbering/counts, buffer sizing, instruction size, key register indices, and declares `kgdb_breakinst()`, `arch_kgdb_breakpoint()`, and optional breakpoint handler support. Integration is the remote-debugging stub; study the exact register packet layout because GDB compatibility depends on it.

## `sources/bpf-next/arch/loongarch/include/asm/kprobes.h`
Architecture kprobes interface and per-probe/per-CPU state. It defines `MAX_INSN_SIZE`, instruction-slot icache flushing, `kprobe_opcode_t`, `arch_specific_insn`, `prev_kprobe`, `kprobe_ctlblk`, and declares the breakpoint/singlestep/fault handlers. Integration is dynamic instrumentation built on `inst.h` and `cacheflush.h`; study note is that only up to two instructions are modeled per slot.

## `sources/bpf-next/arch/loongarch/include/asm/kvm_csr.h`
Guest CSR access layer for KVM. It wraps `gcsrrd/gcsrwr/gcsrxchg`, generates a large set of guest-CSR read/write helpers, exposes save/restore macros against `struct loongarch_csrs`, and declares IOCSR emulation. Integration is guest world-switch and CSR virtualization; the main study point is the split between direct hardware guest CSR access and software CSR shadow state.

## `sources/bpf-next/arch/loongarch/include/asm/kvm_dmsintc.h`
KVM model for the DMS interrupt controller. It defines controller state (`msg_addr_base/size`, `cpu_mask`) plus per-vCPU `vector_map` storage and declares registration/injection/MSI-delivery functions. Integration is one of several virtual interrupt backends in the LoongArch KVM stack.

## `sources/bpf-next/arch/loongarch/include/asm/kvm_eiointc.h`
KVM virtual external I/O interrupt controller definition. It provides hardware and virtual register maps, feature bits, IRQ/core routing limits, and `struct loongarch_eiointc` with enable/bounce/isr/coreisr/coremap software state. Integration is guest interrupt routing for large IRQ spaces; study the duplicated hardware-style and software bitmaps because both affect delivery semantics.

## `sources/bpf-next/arch/loongarch/include/asm/kvm_host.h`
Primary LoongArch KVM architecture header. It defines VM/VCPU stats, memory-slot arch flags, host context save area, `kvm_arch` VM state, CSR shadow storage, vCPU architectural state (`gprs`, CSR/FPU/LBT, timers, IRQ/exception pending bits, cpucfg, PV steal-time cache), KVM request bits, feature flags, and many core helper declarations. This is the integration center for KVM MMU, interrupt controllers, timers, PMU, and world switch; study it first when tracing any KVM path.

## `sources/bpf-next/arch/loongarch/include/asm/kvm_ipi.h`
KVM model for virtual IOCSR-based IPIs. It defines the emulated register block offsets, `struct loongarch_ipi`, per-vCPU `ipi_state`, and the registration entry point. Integration is guest SMP interrupt signaling.

## `sources/bpf-next/arch/loongarch/include/asm/kvm_mmu.h`
Secondary MMU helper layer for KVM. It defines `kvm_pte_t`, page-table walk context `kvm_ptw_ctx`, writeability/dirty conventions, minimal cache sizing, and a set of inline walkers/editors such as `kvm_pgtable_offset()`, `kvm_pte_present()`, and `kvm_ptw_enter/exit()`. Integration is GPA-to-HPA translation and dirty/access tracking; the main study point is that KVM repurposes some software PTE bits (`_PAGE_MODIFIED`) differently from host MM.

## `sources/bpf-next/arch/loongarch/include/asm/kvm_para.h`
LoongArch KVM paravirtual and hypercall ABI. It encodes hypercall vendor/code fields, defines service/debug/user-service hypercalls, steal-time layout, and provides inline wrappers `kvm_hypercall0..5()` using the `hvcl` instruction with fixed argument registers `a0..a5`. Integration is guest-side PV support; risks are strict calling convention dependence and feature gating through `CONFIG_PARAVIRT`.

## `sources/bpf-next/arch/loongarch/include/asm/kvm_pch_pic.h`
KVM virtual PCH PIC model. It defines the MMIO register map, ID/version layout, route/vector tables, interrupt state registers, and the `loongarch_pch_pic` state object, plus setters for routed IRQ/MSI injection. Integration is chipset-style IRQ virtualization beneath EIOINTC/MSI routing.

## `sources/bpf-next/arch/loongarch/include/asm/kvm_types.h`
Single KVM arch constant header. It sets `KVM_ARCH_NR_OBJS_PER_MEMORY_CACHE` to 40 for the generic KVM MMU cache allocator. Integration is small but ABI-relevant for memory-cache sizing.

## `sources/bpf-next/arch/loongarch/include/asm/kvm_vcpu.h`
Operational helpers and prototypes for LoongArch KVM vCPUs. It defines guest interrupt bit meanings, IRQ-line field packing, MMIO completion hooks, FPU/LSX/LASX/LBT ownership entry points, timer helpers, and inline queue/dequeue/register-access/PV-feature helpers. Integration is the per-vCPU execution surface; study it with `kvm_host.h` and interrupt-controller headers to understand injection flow.

## `sources/bpf-next/arch/loongarch/include/asm/lbt.h`
Manages LoongArch Binary Translation (LBT) state ownership, save/restore, and user-context transfer. It mirrors the FPU ownership model with `enable_lbt`, `own_lbt`, `lose_lbt`, `init_lbt`, and live-context flag checks, all gated by runtime `cpu_has_lbt` and optional `CONFIG_CPU_HAS_LBT`. Integration is task-switch and exception handling for translation state; the key study point is parity with FPU state handling.

## `sources/bpf-next/arch/loongarch/include/asm/linkage.h`
Assembler linkage and symbol-start wrappers specialized for LoongArch, with CFI integration. It defines `SYM_FUNC_START/END` variants, code-start helpers, and a specialized `SYM_SIGFUNC_START` that emits full DWARF unwind annotations for signal trampolines and works around a libgcc bug by inserting a `nop`. Integration is assembly ABI/unwind correctness; the signal-frame CFI block is the most important part to study.

## `sources/bpf-next/arch/loongarch/include/asm/local.h`
Implements `local_t` on top of `atomic_long_t`, including fast local add/sub/inc/dec and return/test/cmpxchg helpers. It selects AMO or LL/SC backends for `local_add_return`/`local_sub_return`, reuses atomic-long helpers elsewhere, and defines low-level `__local_*` macros for percpu usage. Integration is local per-CPU-style counters; a visible risk is that `__local_dec(l)` increments instead of decrementing, which looks like a real bug or at least a dangerous typo.
