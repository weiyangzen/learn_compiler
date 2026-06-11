## `sources/bpf-next/arch/powerpc/include/asm/systemcfg.h`
Purpose: defines the PPC64 `struct systemcfg` layout and ABI version markers (`SYSTEMCFG_MAJOR/MINOR`) for boot/runtime-exported machine data such as CPU count, memory size, timebase frequency, and L1 cache sizes. Dependencies/integration: gated by `CONFIG_PPC64`, uses fixed-width Linux types, and exports `extern struct systemcfg *systemcfg`; risk/study note: many fields are marked `(NU)` and comments imply legacy compatibility constraints, so offsets and versioning are more important here than semantics.

## `sources/bpf-next/arch/powerpc/include/asm/task_size_32.h`
Purpose: computes 32-bit user/kernel virtual layout constants (`USER_TOP`, `TASK_SIZE`, `TASK_UNMAPPED_BASE`, module window placement) from config knobs. Dependencies/integration: depends on `CONFIG_PPC_8xx`, `CONFIG_PPC_BOOK3S_32`, `CONFIG_TASK_SIZE`, `CONFIG_PAGE_OFFSET`, `CONFIG_MODULES_SIZE`, and Linux size macros; risk/study note: the `#error` guards user/kernel overlap, and small alignment differences here directly affect mmap search space and module addressability.

## `sources/bpf-next/arch/powerpc/include/asm/task_size_64.h`
Purpose: defines supported 64-bit task address limits (64TB..4PB), 32-bit compat task size, default map windows, stack tops, and mmap boundary helpers. Dependencies/integration: behavior pivots on `CONFIG_PPC_64K_PAGES` and `CONFIG_PPC_BOOK3S_64`, plus runtime `is_32bit_task()`; risk/study note: `arch_get_mmap_base()`/`arch_get_mmap_end()` encode mixed 32/64-bit placement policy, so any ABI change here affects user VA layout and MAP_FIXED validation.

## `sources/bpf-next/arch/powerpc/include/asm/tce.h`
Purpose: supplies minimal TCE/IOMMU constants for PowerPC DMA translation entries, including bus type (`TCE_VB`, `TCE_PCI`) and permission bits. Dependencies/integration: kernel-only, layered on `<asm/iommu.h>`; risk/study note: comment distinguishes virtual-bus vs PCI format and HW/SW coherency, but only flag values are present here, so semantics live elsewhere.

## `sources/bpf-next/arch/powerpc/include/asm/text-patching.h`
Purpose: central inline API for runtime instruction/data patching, branch synthesis, branch analysis, and ABI-aware function entry normalization. Important symbols: `create_branch()`, `patch_instruction()`, `patch_branch()`, `ppc_function_entry()`, `ppc_kallsyms_lookup_name()`, ABIv1/v2 TOC-entry detection, and common opcodes like `PPC_INST_LD_TOC`. Dependencies/integration: uses PowerPC instruction helpers, kallsyms, branch opcode encodings, and config-specific ELF ABI rules; risk/study note: this is hot-path infrastructure for ftrace/livepatch/kprobes, so branch-range checks, alignment requirements, and local-vs-global entry handling are the key correctness points.

## `sources/bpf-next/arch/powerpc/include/asm/thread_info.h`
Purpose: defines low-level per-thread state sizing/alignment and `struct thread_info`, plus TIF/TLF flag numbers and helper predicates. Dependencies/integration: stack geometry depends on `CONFIG_KASAN`, `CONFIG_VMAP_STACK`, `CONFIG_SMP`, compat mode, and PPC32/PPC64 accounting/livepatch options; risk/study note: flag numbering is ABI-to-assembly sensitive, `arch_within_stack_frames()` walks PPC frame chains for stack-object validation, and `clear_tsk_compat_task(tsk)` visibly references `p` instead of `tsk`, which is worth verifying in wider context.

## `sources/bpf-next/arch/powerpc/include/asm/time.h`
Purpose: declares PowerPC timebase/decrementer globals, conversion helpers, and per-CPU timer state accessors. Dependencies/integration: uses SPR access (`mfspr/mtspr`), CPU feature checks, VDSO timebase helpers, per-CPU storage, and config hooks for SPLPAR/KVM; risk/study note: `set_dec()` encodes the BookE vs classic PPC off-by-one interrupt semantic, and the duplicated `extern u64 decrementer_max;` is harmless but visible duplication.

## `sources/bpf-next/arch/powerpc/include/asm/timex.h`
Purpose: minimal timex interface exposing `CLOCK_TICK_RATE`, `cycles_t`, and `get_cycles()` as the timebase register. Dependencies/integration: kernel-only, backed by `<asm/vdso/timebase.h>` and cputable definitions; risk/study note: this is simple but ABI-relevant for generic timekeeping/perf code expecting cycle counters.

## `sources/bpf-next/arch/powerpc/include/asm/tlb.h`
Purpose: PowerPC-specific TLB shootdown glue on top of `asm-generic/tlb.h`, including page-table invalidation policy and locality helpers. Dependencies/integration: behavior differs for radix vs hash MMU, 32-bit Book3S hash PTEs, and SMP cpumask topology; risk/study note: `tlb_needs_table_invalidate()` and `arch_supports_page_table_move()` are effectively radix feature gates, while `mm_is_core_local()`/`mm_is_thread_local()` shape shootdown optimization scope.

## `sources/bpf-next/arch/powerpc/include/asm/tlbflush.h`
Purpose: selects the correct TLB flush implementation header (`book3s` vs `nohash`) based on `CONFIG_PPC_BOOK3S`. Dependencies/integration: this is a dispatch shim only; risk/study note: all semantics are delegated, so it is useful mainly for understanding architecture split points.

## `sources/bpf-next/arch/powerpc/include/asm/tm.h`
Purpose: kernel-side declarations for transactional memory reclaim/recheckpoint/save/restore helpers and the global `tm_suspend_disabled`. Dependencies/integration: includes UAPI TM cause codes and depends on `struct thread_struct` definitions elsewhere; risk/study note: no inline semantics here, but these declarations sit on the path for restoring checkpointed CPU state after TM abort/exception handling.

## `sources/bpf-next/arch/powerpc/include/asm/topology.h`
Purpose: exposes NUMA/topology helpers for CPU-to-node, bus-to-node, sibling/core/die masks, and SMT online/primary-thread policy. Dependencies/integration: heavily config-gated by `CONFIG_NUMA`, `CONFIG_PPC_SPLPAR`, `CONFIG_SMP`, `CONFIG_HOTPLUG_CPU`, and `CONFIG_HOTPLUG_SMT`; risk/study note: many APIs collapse to stubs without NUMA/SMP, so call sites must tolerate no-op behavior and node-0 fallback in early boot.

## `sources/bpf-next/arch/powerpc/include/asm/trace.h`
Purpose: declares PowerPC tracepoints for interrupts, hypercalls, RTAS/OPAL calls, hash faults, and TLB invalidation activity. Dependencies/integration: uses Linux tracepoint macros plus config-specific subsystems (`CONFIG_PPC_PSERIES`, `CONFIG_PPC_RTAS`, `CONFIG_PPC_POWERNV`, `CONFIG_PPC_64S_HASH_MMU`); risk/study note: trace payloads include endian conversion and dynamic arrays, so ABI stability for tooling depends on these field layouts.

## `sources/bpf-next/arch/powerpc/include/asm/trace_clock.h`
Purpose: registers the PowerPC timebase trace clock (`trace_clock_ppc_tb`) as an architecture clock source. Dependencies/integration: tiny interface used by tracing core; risk/study note: correctness depends on the external implementation being monotonic enough for trace ordering.

## `sources/bpf-next/arch/powerpc/include/asm/tsi108.h`
Purpose: register map and helper API for the Tundra TSI108 host bridge/memory controller. Important symbols: block offsets/sizes, PCI/PB error/status registers, PHY type constants, `hw_info`, `tsi108_read_reg()`/`tsi108_write_reg()`, and config-space helpers. Dependencies/integration: uses big-endian MMIO accessors and PCI bridge infrastructure; risk/study note: global `tsi108_csr_vir_base`/`tsi108_pci_cfg_base` make this stateful platform code, and all offsets are hardware ABI.

## `sources/bpf-next/arch/powerpc/include/asm/tsi108_irq.h`
Purpose: enumerates TSI108 interrupt vectors, PCI INTA-D demux IRQs, and related controller constants. Dependencies/integration: pure numeric binding layer for board/platform IRQ setup; risk/study note: vector numbering and `TSI108_MAX_VECTORS` are hardware-facing and must stay synchronized with dispatch tables and MPIC wiring.

## `sources/bpf-next/arch/powerpc/include/asm/tsi108_pci.h`
Purpose: adds TSI108 PCI-specific register offsets and setup/interrupt helper declarations. Dependencies/integration: builds on `tsi108.h`, device tree nodes, and IRQ descriptors; risk/study note: the register offsets define inbound/outbound window programming, so consumers likely manipulate address translation state directly.

## `sources/bpf-next/arch/powerpc/include/asm/types.h`
Purpose: kernel wrapper around UAPI PowerPC types, mainly re-exporting `__vector128` as `vector128`. Dependencies/integration: thin bridge from `<uapi/asm/types.h>`; risk/study note: vector alignment matters for ABI and signal/ptrace data structures.

## `sources/bpf-next/arch/powerpc/include/asm/uaccess.h`
Purpose: architecture implementation of scalar user access, bulk copy, clear-user, masked/speculation-safe user access, and machine-check-safe copy-to-user variants. Important symbols: `get_user`/`put_user`, `raw_copy_*_user`, KUAP-aware `user_access_begin/end`, multiple masking strategies, and fixup-table inline asm. Dependencies/integration: ties together exception tables, KUAP, speculative execution barriers, VMX copy paths, page/task size layout, and compiler support (`CONFIG_CC_HAS_ASM_GOTO_OUTPUT`); risk/study note: this is security-critical and extremely configuration-sensitive, especially around prefixed instruction forms, masking strategy selection, and fallback/error paths.

## `sources/bpf-next/arch/powerpc/include/asm/udbg.h`
Purpose: defines the early debug console interface via function pointers and many platform-specific init hooks. Dependencies/integration: used during very early boot before full console/driver bring-up, spanning UART, RTAS, OPAL, Apple, CPM, PS3, etc.; risk/study note: callers must expect transport availability to vary, and the global function-pointer model makes initialization order important.

## `sources/bpf-next/arch/powerpc/include/asm/uic.h`
Purpose: declares PPC4xx UIC tree initialization and IRQ fetch functions. Dependencies/integration: kernel-only, very small platform IRQ hook; risk/study note: semantics are external, so this header mainly marks the PPC4xx interrupt-controller integration point.

## `sources/bpf-next/arch/powerpc/include/asm/ultravisor-api.h`
Purpose: defines Ultravisor return-code aliases and opcode numbers for secure-VM management calls. Dependencies/integration: reuses hypervisor return codes from `<asm/hvcall.h>`; risk/study note: these numeric opcodes are external firmware ABI and should be treated as stable contract values.

## `sources/bpf-next/arch/powerpc/include/asm/ultravisor.h`
Purpose: wraps ultravisor operations in inline helpers and guards PTCR writes when Ultravisor firmware is present. Dependencies/integration: depends on `ucall_norets()`, firmware feature detection, and early device-tree scanning; risk/study note: `set_ptcr_when_no_uv()` encodes a critical privilege distinction, and the rest of the helpers are thin ABI-preserving call veneers.

## `sources/bpf-next/arch/powerpc/include/asm/uninorth.h`
Purpose: large register/bitfield catalog for Apple UniNorth/U2/U3 host bridge, AGP, clocks, power management, and HyperTransport. Dependencies/integration: kernel-only hardware-definition header for PowerMac platforms; risk/study note: comments document ordering-sensitive AGP/GART sequences and mixed endian register domains, which are the main behavioral clues visible here.

## `sources/bpf-next/arch/powerpc/include/asm/unistd.h`
Purpose: kernel-side syscall-number wrapper plus arch capability macros (`__ARCH_WANT_*`) that select generic syscall implementations. Dependencies/integration: includes UAPI syscall numbers and branches on `CONFIG_PPC32`/`CONFIG_PPC64`; risk/study note: these flags materially shape syscall table composition and compat behavior.

## `sources/bpf-next/arch/powerpc/include/asm/unistd32.h`
Purpose: trivial wrapper exposing generated 32-bit syscall numbers. Dependencies/integration: includes `<asm/unistd_32.h>`; risk/study note: no logic here, but generated header dependency matters for build flow.

## `sources/bpf-next/arch/powerpc/include/asm/uprobes.h`
Purpose: defines PowerPC-specific uprobe opcode type, software-breakpoint constants, and per-probe/per-task arch storage. Dependencies/integration: tied to `<asm/probes.h>` and breakpoint instruction encoding; risk/study note: `MAX_UINSN_BYTES` is only 8, reflecting the maximum instruction sequence moved to XOL for PPC uprobes.

## `sources/bpf-next/arch/powerpc/include/asm/user.h`
Purpose: declares the legacy `struct user` core-dump descriptor with register image and memory segment metadata. Dependencies/integration: used by core dump / debugger compatibility layers, built on ptrace register structs and page sizing; risk/study note: comments show this is gdb-facing ABI, so field order/size is compatibility-sensitive even if some fields are obsolete.

## `sources/bpf-next/arch/powerpc/include/asm/vas.h`
Purpose: common in-kernel API and data structures for Virtual Accelerator Switch windows on PowerNV and pSeries, including user-window lifetime tracking and send/receive window attributes. Dependencies/integration: ties together mm context accounting, process references, NX/GZIP coprocessor exposure, hypervisor capability queries, and user-space ioctl API from `vas-api.h`; risk/study note: window lifecycle spans pid/mm references, DLPAR/migration closure, and CP_ABORT side effects, so ownership/refcount rules are the main study point.

## `sources/bpf-next/arch/powerpc/include/asm/vdso.h`
Purpose: top-level PowerPC vDSO constants, generated offset inclusion, and small assembler helper macros for 32/64-bit vDSO functions. Dependencies/integration: depends on generated `vdso{32,64}-offsets.h` and separate VDSO32/VDSO64 builds; risk/study note: symbol-offset macros are part of the kernel-to-user vDSO ABI surface.

## `sources/bpf-next/arch/powerpc/include/asm/vdso/arch_data.h`
Purpose: defines per-arch data copied into the vDSO datapage, including timebase frequency, cache block sizes, and syscall availability bitmaps. Dependencies/integration: layout differs for PPC64 vs PPC32 and uses `NR_syscalls` to size bitmaps; risk/study note: this is user-visible shared memory layout, so padding and field order are ABI-critical.

## `sources/bpf-next/arch/powerpc/include/asm/vdso/clocksource.h`
Purpose: advertises the PowerPC vDSO clocksource mode as `VDSO_CLOCKMODE_ARCHTIMER`. Dependencies/integration: consumed by generic vDSO time code; risk/study note: tiny header, but it hard-selects the VDSO clockmode contract.

## `sources/bpf-next/arch/powerpc/include/asm/vdso/getrandom.h`
Purpose: provides vDSO-side syscall fallback for `getrandom()` and inline access to `vdso_u_rng_data`. Dependencies/integration: relies on PowerPC syscall register conventions, `__NR_getrandom`, and position-independent LR-based symbol addressing; risk/study note: register clobber lists and branch-on-summary-overflow error handling are the important assembly details.

## `sources/bpf-next/arch/powerpc/include/asm/vdso/gettimeofday.h`
Purpose: PowerPC vDSO glue for `gettimeofday`, `clock_gettime`, `clock_getres`, direct timebase reads, and syscall fallbacks for 32/64-bit ABIs. Dependencies/integration: couples vDSO generic code with PPC syscall ABI, timebase access, and 32-bit time64 compat paths; risk/study note: `VDSO_DELTA_NOMASK` assumes full-width clocksource masks, and PPC32 has a custom `vdso_shift_ns()` to avoid 64-bit-shift cost.

## `sources/bpf-next/arch/powerpc/include/asm/vdso/processor.h`
Purpose: defines vDSO-safe thread-priority hint macros and `cpu_relax()` using feature fixups. Dependencies/integration: PPC64 gets real HMT/pause semantics; PPC32 falls back to `barrier()`; risk/study note: `cpu_relax()` behavior changes across POWER10 via `CPU_FTR_ARCH_31`, which matters for spin-wait tuning.

## `sources/bpf-next/arch/powerpc/include/asm/vdso/timebase.h`
Purpose: low-level timebase read/write primitives for kernel/vDSO, including 32-bit rollover-safe `get_tb()`. Dependencies/integration: uses CPU feature fixups, 8xx special instructions, and SPR register numbers; risk/study note: the PPC64 Cell/e500 path contains a TB-bug retry loop, while 32-bit correctness depends on the upper/lower/upper consistency check.

## `sources/bpf-next/arch/powerpc/include/asm/vdso/vsyscall.h`
Purpose: thin wrapper to include generic vDSO/vsyscall support after PowerPC datapage definitions. Dependencies/integration: depends on `asm/vdso_datapage.h`; risk/study note: nothing complex here beyond include order.

## `sources/bpf-next/arch/powerpc/include/asm/vdso_datapage.h`
Purpose: exposes the kernel-side vDSO datapage include and an assembler `get_datapage` macro for PIC access. Dependencies/integration: kernel-only, split between C and assembler consumers; risk/study note: the closing comment references `_SYSTEMCFG_H` instead of the actual guard, suggesting a harmless copy/paste typo.

## `sources/bpf-next/arch/powerpc/include/asm/vermagic.h`
Purpose: composes PowerPC module vermagic fragments for patchable-entry/mprofile and relocatable-kernel modes. Dependencies/integration: used by module build/version matching; risk/study note: small header, but these strings affect load-time module compatibility checks.

## `sources/bpf-next/arch/powerpc/include/asm/vga.h`
Purpose: PowerPC VGA text-mode access helpers, endian-adjusted screen word accessors, and framebuffer mapping policy. Dependencies/integration: only meaningful with `CONFIG_VGA_CONSOLE` or `CONFIG_MDA_CONSOLE`, using little-endian conversions even on big-endian CPUs; risk/study note: `VGA_MAP_MEM` differs on PPC64 vs PPC32, and the endian helpers are essential for correct text-console rendering.

## `sources/bpf-next/arch/powerpc/include/asm/video.h`
Purpose: PowerPC override for framebuffer page protection selection via `pgprot_framebuffer()`. Dependencies/integration: delegates to `__phys_mem_access_prot()` and then includes generic video helpers; risk/study note: the arch-specific mapping policy lives entirely in that protection helper.

## `sources/bpf-next/arch/powerpc/include/asm/vio.h`
Purpose: defines the IBM virtual I/O bus device/driver model, DMA entitlement tracking (CMO), PFO operation descriptor, and helper registration APIs. Dependencies/integration: bridges OF device nodes, hypervisor calls, DMA mapping, interrupts, and driver model infrastructure; risk/study note: `struct vio_dev` embeds entitlement accounting and family type, so DMA-heavy drivers need to understand CMO behavior, not just normal bus probing.

## `sources/bpf-next/arch/powerpc/include/asm/vmalloc.h`
Purpose: indicates whether huge vmalloc mappings at PUD/PMD level are supported. Dependencies/integration: enabled only with `CONFIG_HAVE_ARCH_HUGE_VMAP` and gated at runtime by `radix_enabled()`; risk/study note: comments explicitly exclude HPT from huge vmalloc support.

## `sources/bpf-next/arch/powerpc/include/asm/vphn.h`
Purpose: defines constants and prototype for querying home-node associativity via `H_HOME_NODE_ASSOCIATIVITY`. Dependencies/integration: hypervisor-facing NUMA/topology hook; risk/study note: the comment says “24 be32 values” while `VPHN_ASSOC_BUFSIZE` arithmetic uses `sizeof(u16)`, so that mismatch is worth checking against callers.

## `sources/bpf-next/arch/powerpc/include/asm/word-at-a-time.h`
Purpose: PowerPC implementation of zero-byte scanning primitives and unaligned zero-padded word load for fast string/memory routines. Dependencies/integration: highly endian- and width-specific, using PPC bit operations, `cmpb`, count-leading-zeros, and exception-table fixups; risk/study note: this is performance-critical libc/kernel-search substrate, and the little-endian 64-bit path is materially different from other cases.

## `sources/bpf-next/arch/powerpc/include/asm/xics.h`
Purpose: common definitions for XICS interrupt controllers (ICP/ICS), per-CPU priority stack management, and initialization hooks across native/RTAS/OPAL variants. Dependencies/integration: spans IRQ domains, SMP IPIs, per-CPU CPPR tracking, and platform-specific controller backends; risk/study note: `xics_push_cppr()`/`xics_pop_cppr()` maintain nested interrupt priorities with a very small fixed stack, so overflow/underflow warnings matter.

## `sources/bpf-next/arch/powerpc/include/asm/xive-regs.h`
Purpose: register/bitfield catalog for XIVE ESB state machine MMIO and Thread Management (TM/TIMA) register layout. Dependencies/integration: hardware ABI header consumed by XIVE drivers/KVM; risk/study note: comments here are unusually valuable because they document ESB PQ-state semantics and special side-effecting loads/stores, which are not obvious from offsets alone.

## `sources/bpf-next/arch/powerpc/include/asm/xive.h`
Purpose: declares the XIVE frontend/backend API, per-IRQ/per-queue data structures, and runtime feature checks for native and spapr XIVE. Dependencies/integration: tied to OPAL, MMIO TIMA/ESB pages, SMP bring-up, KVM virtualization support, and interrupt routing; risk/study note: `struct xive_irq_data` caches ESB/MMIO state and software `saved_p`/`stale_p` bookkeeping, making correctness depend on synchronization with hardware queue state.

## `sources/bpf-next/arch/powerpc/include/asm/xmon.h`
Purpose: exports XMON debugger entry points and a common `xmon_printf()` interface. Dependencies/integration: config-gated, callable from exception/IRQ contexts; risk/study note: mostly declarations, but the stubs preserve buildability when `CONFIG_XMON` is off.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/Kbuild`
Purpose: declares generated UAPI syscall headers `unistd_32.h` and `unistd_64.h`. Dependencies/integration: this drives header generation during build; risk/study note: user-visible syscall number headers are build artifacts, not hand-maintained sources.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/auxvec.h`
Purpose: defines PowerPC-specific ELF auxiliary vector entries for cache sizes, ignored compatibility entry, vDSO location, and minimum signal stack size. Dependencies/integration: user ABI for libc/loader behavior; risk/study note: cache “block size” vs “line size/associativity” distinction is explicitly documented and relevant to runtime tuning.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/bitsperlong.h`
Purpose: sets `__BITS_PER_LONG` from `__powerpc64__` and then includes generic helpers. Dependencies/integration: basic user-space ABI typing; risk/study note: trivial but foundational for all structure layouts.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/bootx.h`
Purpose: defines the BootX-to-kernel boot information structure used on old Macintosh PowerPC systems. Dependencies/integration: mixes firmware/device-tree/framebuffer/ramdisk/command-line transport in a fixed binary layout; risk/study note: the structure is versioned and architecture-flagged, so historical bootloader compatibility depends on preserving these exact fields.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/byteorder.h`
Purpose: selects little- vs big-endian byteorder helpers based on `__LITTLE_ENDIAN__`. Dependencies/integration: user ABI header with no extra PowerPC logic; risk/study note: simple dispatch, but it reflects dual-endian architecture support.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/cputable.h`
Purpose: publishes PowerPC `AT_HWCAP`/`AT_HWCAP2` feature bits to user space. Dependencies/integration: consumed by libc/JITs/runtime dispatchers; risk/study note: comments warn that future allocations need firmware coordination, underscoring that these bit positions are stable ABI.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/eeh.h`
Purpose: exposes EEH PCI error-state constants and error function/type enumerations. Dependencies/integration: user-visible diagnostics ABI for EEH tooling; risk/study note: values map low-level error capture categories and should not be renumbered.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/elf.h`
Purpose: major PowerPC ELF ABI header covering relocations, register-set sizes/types, vector/VSX note layouts, and ELF class/data values. Dependencies/integration: ties ptrace/core-dump/signal context/userland linker semantics together across PPC32/PPC64 and endianness; risk/study note: this is one of the densest ABI headers in the set, and the VMX/VSX overlap commentary is essential to understanding signal/core note layouts.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/epapr_hcalls.h`
Purpose: defines ePAPR hypercall tokens, vendor IDs, byte-channel limits, and return codes. Dependencies/integration: guest/hypervisor ABI used by paravirtualized environments and KVM extensions; risk/study note: `_EV_HCALL_TOKEN()` composition is the key convention.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/errno.h`
Purpose: imports generic errno values but overrides `EDEADLOCK` to 58. Dependencies/integration: user ABI compatibility layer; risk/study note: the explicit undef/redef shows PowerPC diverges from generic numbering here.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/fcntl.h`
Purpose: adds PowerPC-specific/open-coded `O_*` flag values before generic fcntl inclusion. Dependencies/integration: user ABI for file open flags; risk/study note: values must match libc/kernel expectations exactly.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/ioctl.h`
Purpose: defines PowerPC ioctl encoding field widths and direction bits. Dependencies/integration: foundational for all subsequent `_IO*()` constants; risk/study note: `_IOC_SIZEBITS` and `_IOC_DIRBITS` are ABI-defining.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/ioctls.h`
Purpose: PowerPC terminal/file ioctl number catalog, including tty, serial, pty, RS485, ISO7816, and modem bits. Dependencies/integration: layered on the PowerPC ioctl encoding; risk/study note: this is direct user ABI, and a few values are literal hex constants rather than generated macros for compatibility.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/ipcbuf.h`
Purpose: defines PowerPC `ipc64_perm` layout with explicit padding for IPC ABIs. Dependencies/integration: used by msg/sem/shm UAPIs; risk/study note: padding and 64-bit spare fields are deliberate compatibility space.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/kvm.h`
Purpose: large PowerPC KVM ABI header covering vCPU regs/sregs, guest debug, BookE MMU state, HTAB, MMUv3, XICS/XIVE device APIs, one-reg IDs, perf/PMU registers, TM state, and many PPC-specific ioctls/structures. Dependencies/integration: this is the primary user/kernel virtualization ABI for PPC guests and userspace VMMs; risk/study note: nearly every numeric constant here is externally consumed, and the feature/update-bit model in `kvm_sregs` is the main key to partial compatibility across CPU generations.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/kvm_para.h`
Purpose: defines the shared “magic page” structure and feature bits for paravirtualized PPC KVM guests. Dependencies/integration: includes ePAPR hypercall token rules and documents shared-state semantics between host and guest; risk/study note: comments clarify that fields may only be appended, making this struct a forward-compatible ABI block.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/mman.h`
Purpose: PowerPC-specific mmap/protection constants, notably `PROT_SAO`, several `MAP_*` flags, mlock flags, and execute-disable pkey support. Dependencies/integration: extends generic mmap common definitions; risk/study note: `PKEY_DISABLE_EXECUTE` and overridden `PKEY_ACCESS_MASK` are PowerPC-specific user ABI.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/msgbuf.h`
Purpose: defines `msqid64_ds` layout with PPC32/PPC64 time-field differences and reserved padding. Dependencies/integration: System V message queue ABI built on `ipc64_perm`; risk/study note: time-field split/high parts on 32-bit are compatibility-sensitive.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/nvram.h`
Purpose: exposes PowerPC NVRAM partition signatures, PowerMac XPRAM offsets/structures, and `/dev/nvram` ioctls. Dependencies/integration: user-space tooling ABI for firmware/NVRAM management; risk/study note: partition signatures and obsolete ioctl support suggest long compatibility tail.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/opal-prd.h`
Purpose: UAPI for the OPAL PRD diagnostics misc device, including version query and SCOM read/write ioctls. Dependencies/integration: PowerNV firmware/userspace diagnostics bridge; risk/study note: kernel-interface versioning is explicit, while actual PRD message contents are intentionally left private.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/papr-hvpipe.h`
Purpose: defines the header format and ioctl for `/dev/papr-hvpipe` handles. Dependencies/integration: PAPR miscdevice ABI using shared ioctl ID space; risk/study note: only two header flags are defined (`MSG_AVAILABLE`, `LOST_CONNECTION`), so consumers need to treat the payload protocol as separate.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/papr-indices.h`
Purpose: UAPI for PAPR indices/sensor/indicator miscdevice operations. Dependencies/integration: shared ioctl namespace plus a union-based IO block for either “get indices” or dynamic sensor/indicator requests; risk/study note: location-code string sizing follows a PAPR+ limit and is part of the wire contract.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/papr-miscdev.h`
Purpose: reserves the shared ioctl type ID (`0xb2`) for PAPR miscdevices. Dependencies/integration: included by several other UAPI headers in this subset; risk/study note: changing it would break all those ioctl encodings.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/papr-physical-attestation.h`
Purpose: defines the 4K-bounded attestation command block and ioctl for `/dev/papr-physical-attestation`. Dependencies/integration: PAPR miscdevice ABI with big-endian length/correlator fields inside the payload structure; risk/study note: max-size comment and exact buffer sizing matter because the command is passed through firmware-facing transport.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/papr-platform-dump.h`
Purpose: ioctl definitions for creating/invalidation handles on `/dev/papr-platform-dump`. Dependencies/integration: minimal PAPR miscdevice ABI; risk/study note: only opaque `__u64` dump tags are visible here.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/papr-sysparm.h`
Purpose: defines the system-parameter ioctl block and detailed error semantics for PAPR system parameter get/set operations. Dependencies/integration: PAPR miscdevice ABI with fixed input/output maxima; risk/study note: the `GET` ioctl is `_IOWR` specifically because one parameter requires caller-supplied input, which is easy to miss.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/papr-vpd.h`
Purpose: ioctl and location-code structure for obtaining a `/dev/papr-vpd` handle. Dependencies/integration: tiny PAPR miscdevice ABI; risk/study note: location-code maximum length is part of the external contract.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/perf_event.h`
Purpose: reserves bit 63 of `perf_event_attr.config` as the PPC EBB request flag. Dependencies/integration: consumed by perf userspace; risk/study note: small but ABI-defining.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/perf_regs.h`
Purpose: enumerates PowerPC perf sample register indices and masks, including extended PMU SPR sets for newer ISA levels. Dependencies/integration: user/kernel perf ABI for register capture; risk/study note: the separate `PERF_REG_PMU_MASK_300` and `_31` document CPU-generation-dependent availability.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/posix_types.h`
Purpose: supplies PowerPC-specific base POSIX typedef overrides before generic inclusion. Dependencies/integration: differs between PPC64 and PPC32; risk/study note: this affects user-visible structure layouts transitively.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/ps3fb.h`
Purpose: UAPI for PS3 framebuffer ioctls and the resolution info structure. Dependencies/integration: Linux framebuffer tooling ABI for PS3-specific driver; risk/study note: ioctl numbers and `ps3fb_ioctl_res` layout are the stable contract.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/ptrace.h`
Purpose: defines PowerPC saved-register layout (`pt_regs`/`user_pt_regs`), ptrace offsets, ptrace request numbers, and hardware breakpoint debug structures. Dependencies/integration: central ABI for signal frames, ptrace, core dumps, perf, and debuggers across PPC32/PPC64; risk/study note: field offsets explicitly correspond to `PT_*` constants, so this header is extremely compatibility-sensitive.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/sembuf.h`
Purpose: defines PowerPC `semid64_ds` with PPC32/PPC64 time-field differences and reserved padding. Dependencies/integration: SysV semaphore ABI built atop `ipc64_perm`; risk/study note: 32-bit high/low split fields must match userspace expectations exactly.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/setup.h`
Purpose: exports `COMMAND_LINE_SIZE` as 2048. Dependencies/integration: user/kernel-visible setup limit used by boot interfaces and tooling; risk/study note: simple fixed ABI constant.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/shmbuf.h`
Purpose: defines PowerPC shared-memory descriptor structures (`shmid64_ds`, `shminfo64`) with 32/64-bit time-field layout differences. Dependencies/integration: SysV SHM ABI; risk/study note: explicit spare fields preserve structure size/compatibility.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/sigcontext.h`
Purpose: defines PowerPC signal context layout, including PPC64 embedded GPR/FPR/VMX/VSX save areas and PPC32 pointer semantics. Dependencies/integration: tightly coupled to ptrace and ELF register-set definitions; risk/study note: the long PPC64 comment is the key guide to how VMX/VSX state is packed for signal delivery compatibility.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/signal.h`
Purpose: defines signal numbers, `sigset_t`, `sigaction` layouts, alt-stack sizing, and PPC32 debug-sigreturn extensions. Dependencies/integration: base user signal ABI, with stack sizes differing between PPC32 and PPC64; risk/study note: `SA_RESTORER` and large PPC64 `MINSIGSTKSZ/SIGSTKSZ` values are architecture-specific behavior points.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/socket.h`
Purpose: adds a few PowerPC socket option numbers before including generic socket definitions. Dependencies/integration: user ABI for `setsockopt`/`getsockopt`; risk/study note: numeric values must remain stable.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/spu_info.h`
Purpose: defines SPU DMA/proxy-DMA information blocks and command queue status record layout. Dependencies/integration: Cell/SPU userspace ABI; risk/study note: these structs are hardware-facing snapshots, so exact field widths/layouts matter more than helper logic.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/stat.h`
Purpose: PowerPC `stat`/`stat64` ABI definitions, including legacy `__old_kernel_stat` on 32-bit and nanosecond timestamp support. Dependencies/integration: user ABI differing between PPC32 and PPC64 for `st_nlink` placement and time field widths; risk/study note: comments note compatibility with old glibc struct layout on 32-bit.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/swab.h`
Purpose: enables generic swab support and marks PPC32 as doing 64-bit byte swaps through 32-bit operations. Dependencies/integration: compile-time helper header only; risk/study note: no runtime logic here.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/termbits.h`
Purpose: defines PowerPC `termios`/`ktermios` layout and the full tty flag/speed constant set. Dependencies/integration: direct libc/kernel tty ABI; risk/study note: termios layout and numeric flags must not drift, and this header intentionally states PowerPC `termios` and `ktermios` are the same.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/termios.h`
Purpose: legacy tty structure definitions (`sgttyb`, `tchars`, `ltchars`, `winsize`, `termio`) plus includes for ioctls and modern termbits. Dependencies/integration: preserves older Unix tty ABI compatibility; risk/study note: the reordered `c_cc[]` layout is explicitly for compatibility with “brain dead programs” sharing `termio`/`termios` assumptions.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/tm.h`
Purpose: publishes transactional memory abort cause codes used by kernel and KVM. Dependencies/integration: user-visible numeric reason codes; risk/study note: comment says bit 0 maps to TEXASR persistent-failure state, which is the key semantic.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/types.h`
Purpose: defines PowerPC userspace integer model selection (`int-l64` vs `int-ll64`) and the 16-byte-aligned `__vector128` type. Dependencies/integration: foundational ABI typing, especially for PPC64 legacy user expectations; risk/study note: the conditional `__SANE_USERSPACE_TYPES__` escape hatch preserves historical l64 userspace ABI.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/ucontext.h`
Purpose: defines `ucontext` and PPC32 `mcontext` layouts for signal frame restoration. Dependencies/integration: composed from signal, sigcontext, and ELF register-set definitions, with different PPC32/PPC64 embedding strategies; risk/study note: the large PPC64 reserved sigmask space is an explicit forward-compatibility measure.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/unistd.h`
Purpose: top-level UAPI syscall-number selector that includes generated 32-bit or 64-bit syscall tables based on `__powerpc64__`. Dependencies/integration: user-visible syscall ABI entry point; risk/study note: generated headers are the real source of numbering.

## `sources/bpf-next/arch/powerpc/include/uapi/asm/vas-api.h`
Purpose: user-space VAS API for opening transmit windows, including ioctl number, QoS flag, and `vas_tx_win_open_attr` layout. Dependencies/integration: pairs with kernel `vas.h` infrastructure and miscdevice handling; risk/study note: `version`, `vas_id`, and reserved fields suggest planned ABI extensibility.

## `sources/bpf-next/arch/powerpc/kernel/85xx_entry_mapping.S`
Purpose: early low-level Book3E/85xx assembly to discover the current TLB entry, invalidate all others, install a temporary mapping, switch address spaces, and finally build either boot or kexec execution mappings. Dependencies/integration: manipulates MAS0-7, PID SPRs, TLB0/TLB1, MSR/SRR0/SRR1, and compile-time mode macros like `ENTRY_MAPPING_BOOT_SETUP`/`ENTRY_MAPPING_KEXEC_SETUP`; risk/study note: this code is translation-off/exception-sensitive bootstrap logic where entry selection, IPROT handling, and exact TLB invalidation ordering are the critical things to study.

## `sources/bpf-next/arch/powerpc/kernel/Makefile`
Purpose: build script for `arch/powerpc/kernel`, selecting objects by config, tuning compiler flags for early boot/sensitive code, and disabling tracing/sanitizers where unsafe. Dependencies/integration: heavily driven by `CONFIG_PPC32/64`, early boot, KASAN/KCSAN/KCOV/UBSAN, kprobes, VDSO wrappers, relocatable kernels, RTAS/KVM/XIVE/etc.; risk/study note: this file shows which objects are considered translation-off or instrumentation-hostile (`prom_init`, `cputable`, `btext`, `setup_64`, `paca`, `traps` on PPC64), making it a useful map of sensitive execution paths.
