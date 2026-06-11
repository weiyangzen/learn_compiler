## `sources/bpf-next/arch/s390/include/asm/ftrace.h`
s390 ftrace arch contract: defines `MCOUNT_INSN_SIZE=6`, `FTRACE_ADDR`, `ARCH_SUPPORTS_FTRACE_OPS`, call-site NOP generation, and register helpers for `struct ftrace_regs`. Key inline pieces are `return_address()`, `arch_ftrace_get_regs()`, IP/frame/return-address accessors, optional `arch_ftrace_set_direct_caller()` under `CONFIG_DYNAMIC_FTRACE_WITH_DIRECT_CALLS`, and syscall symbol matching that strips `__s390x_` prefixes. Integration is with stack layout (`struct stack_frame`), `pt_regs`, module hotpatch trampolines, and assembly-side `FTRACE_GEN_NOP_ASM`; risk points are exact register-slot assumptions (`gprs[8]`, `gprs[14]`), config-dependent trampoline semantics, and ABI sensitivity of the emitted 6-byte `brcl` NOP/call pattern.

## `sources/bpf-next/arch/s390/include/asm/ftrace.lds.h`
Linker-script helper macros reserve text space for ftrace hotpatch trampolines, sized from `__start_mcount_loc`..`__stop_mcount_loc`. `FTRACE_HOTPATCH_TRAMPOLINES_SIZE()` rounds trampoline storage to mcount entry granularity, and `FTRACE_HOTPATCH_TRAMPOLINES_TEXT` emits aligned linker symbols only when `CONFIG_FUNCTION_TRACER` is enabled. Integration is purely build/link-time; study this together with module/ftrace hotpatch code because any size mismatch breaks runtime patch placement.

## `sources/bpf-next/arch/s390/include/asm/futex.h`
Implements s390 futex atomic ops in user memory via inline asm plus exception-table recovery. `FUTEX_OP_FUNC` generates `__futex_atomic_{set,add,or,and,xor}` using `sacf` user-access enablement, `cs` retry loops, and instrumentation hooks for KMSAN/usercopy tracking; `arch_futex_atomic_op_inuser()` dispatches Linux futex opcodes, and `futex_atomic_cmpxchg_inatomic()` provides cmpxchg with fault handling. Dependencies are `uaccess`, `mmu_context` SACF helpers, extable macros, and futex core; main risks are correctness of access-mode switching and subtle interaction between fault paths, usercopy instrumentation, and retry loops.

## `sources/bpf-next/arch/s390/include/asm/gmap_helpers.h`
Pure declaration header for KVM guest mapping helpers: zap/discard page ranges, disable COW sharing, and mark PTEs unused. Its role is to expose mm/KVM coupling points around `struct mm_struct` and gmap-backed address spaces. Study notes: behavior is entirely elsewhere; only safe inference here is that guest mappings can force mm policy changes like COW-sharing disablement.

## `sources/bpf-next/arch/s390/include/asm/hardirq.h`
Minimal hardirq arch hooks backed by lowcore. `local_softirq_pending()`, `set_softirq_pending()`, and `or_softirq_pending()` operate on `get_lowcore()->softirq_pending`; `ack_bad_irq()` logs unexpected vectors. Integration is with generic hardirq accounting and lowcore per-CPU storage; risk is that these helpers assume lowcore access is always valid and cheap.

## `sources/bpf-next/arch/s390/include/asm/hiperdispatch.h`
Declaration-only surface for hiperdispatch control: reset state, add a core, enable/disable. It likely fronts scheduler or topology code but this header exposes only lifecycle hooks. Study notes: no visible state layout here, so integration questions must be answered in implementation files.

## `sources/bpf-next/arch/s390/include/asm/hugetlb.h`
s390 hugepage arch ops: hugepage support is gated by `cpu_has_edat1()`, with explicit hooks for set/get/clear of huge PTEs and inline wrappers for access-flag updates, write-protect, and flush/clear behavior. Notably, userfaultfd write-protect helpers are stubs (`mkuffd_wp`, `clear_uffd_wp`, `uffd_wp` all no-op/0), and `huge_pte_clear()` chooses empty region3 vs segment entry based on entry type. Integration is with generic hugetlb and s390 page-table formats; risk centers on mixed PMD/PUD huge mappings and the deliberately absent UFFD-WP semantics.

## `sources/bpf-next/arch/s390/include/asm/hw_irq.h`
Tiny declaration header for architecture interrupt initialization paths: `init_airq_interrupts()` and `init_cio_interrupts()`. Dependencies are MSI and PCI headers, indicating this is part of I/O interrupt bring-up. No inline logic is visible here.

## `sources/bpf-next/arch/s390/include/asm/idals.h`
Core IDAL helper library for channel I/O DMA addressing. It computes when IDALs are needed (`idal_is_needed()` crossing 2GB), counts 4K/2K words, builds IDAW arrays, normalizes CCW CDAs with optional IDA allocation, and provides `idal_buffer` alloc/free/copy helpers plus null-terminated arrays sized to `CCW_MAX_BYTE_COUNT`. Integration is with `struct ccw1`, DMA address conversion helpers, page allocation, and usercopy; biggest risks are ownership/lifetime of allocated IDAL memory, error unwinding in multi-chunk allocations, and the 31-bit/2GB assumptions embedded in direct-vs-IDAL addressing.

## `sources/bpf-next/arch/s390/include/asm/idle.h`
Defines per-CPU idle accounting state in `struct s390_idle_data` and exports two sysfs device attributes. Important fields include counts, accumulated time, entry timestamps, and `mt_cycles_enter[8]` for multithreading/cycle tracking. Integration is per-CPU stats plus device/sysfs exposure; study note is that update policy and units are external to this header.

## `sources/bpf-next/arch/s390/include/asm/io.h`
s390 I/O mapping facade: exports `xlate_dev_mem_ptr()`/`unxlate_dev_mem_ptr()`, defines `_PAGE_IOREMAP`, and makes `ioport_map()` a stub returning `NULL` because traditional port I/O is not used. Under `CONFIG_PCI`, raw MMIO and memcpy/set helpers are redirected to zPCI implementations, and `pci_iomap*` are arch-private because BAR space is not disjoint on s390. Integration is with generic `asm-generic/io.h` and zPCI MMIO cookies; risk is assuming x86-like I/O port semantics or generic `pci_iomap` behavior.

## `sources/bpf-next/arch/s390/include/asm/ipl.h`
Large boot/re-IPL ABI header. It defines the page-aligned packed `ipl_parameter_block`, length macros for FCP/NVMe/CCW/ECKD layouts, saved-state helpers, `enum ipl_type`, the runtime `ipl_info` descriptor, IPL report aggregation structs, and DIAG 308 subcodes/return codes. Integration spans lowcore, CIO, setup, kexec/reporting, and firmware ABI in `uapi/asm/ipl.h`; risks are layout rigidity (`__packed __aligned(PAGE_SIZE)`), version constraints (`IPL_MAX_SUPPORTED_VERSION`), and multiple transport-specific unions that must exactly match firmware contracts.

## `sources/bpf-next/arch/s390/include/asm/irq.h`
Defines the arch IRQ namespace: base IRQ numbers, external interruption codes, per-CPU `irq_stat` indexed by `enum interruption_class`, external IRQ registration API, and subclass mask support for CR0 programming. `inc_irq_stat()` updates per-CPU counters, while `CR0_IRQ_SUBCLASS_MASK` aggregates enabled subclass bits from control-register definitions. Integration is with low-level interrupt dispatch and control-register management; study focus should be mapping interruption classes to real handlers and how subclass registration manipulates CR0.

## `sources/bpf-next/arch/s390/include/asm/irq_work.h`
One-line arch capability declaration: `arch_irq_work_has_interrupt()` always returns `true`. This tells generic irq_work that s390 can raise an interrupt for queued work rather than relying on polling only. No other state is exposed.

## `sources/bpf-next/arch/s390/include/asm/irqflags.h`
Implements local interrupt mask manipulation using s390 PSW/system-mask instructions: `stosm`, `stnsm`, and `ssm`. Key API is `arch_local_save_flags()`, `arch_local_irq_save()`, enable/disable helpers, and `arch_local_irq_restore()` which only re-enables when saved flags had `ARCH_IRQ_ENABLED`. Integration is generic irqflags plus KMSAN-specific attribute handling; risk is that restore intentionally ignores enabled->external-only distinctions beyond the saved `ARCH_IRQ_ENABLED` bit pair.

## `sources/bpf-next/arch/s390/include/asm/isc.h`
Defines assigned I/O interruption subclasses (`IO_SCH_ISC`, `PCI_ISC`, `AP_ISC`, etc.) and registration functions `isc_register()`/`isc_unregister()`. Its purpose is coordination: centralizing ISC usage so drivers do not collide on the limited 0..7 priority space. Integration is with channel, PCI, crypto, and alert interrupt sources.

## `sources/bpf-next/arch/s390/include/asm/itcw.h`
Declaration-only API for incrementally constructing FCX-enabled transport control words. Exposes size calculation, initialization, DCW/TIDAW append, direct data setup, and finalization around opaque `struct itcw`. Integration is with `asm/fcx.h` I/O control-block types; study note is that buffer layout rules and bounds checking live elsewhere.

## `sources/bpf-next/arch/s390/include/asm/jump_label.h`
s390 static key implementation using 6-byte `brcl` instructions and a packed `__jump_table` entry format. `arch_static_branch()` emits a `brcl 0,label` NOP-like form, while `arch_static_branch_jump()` emits `brcl 15,label` to take the branch by default; key operand constraints vary across Clang and GCC versions. Integration is with generic jump-label patching; risk lies in compiler constraint subtleties and strict dependence on the exact instruction encoding/size.

## `sources/bpf-next/arch/s390/include/asm/kasan.h`
Defines KASAN shadow geometry for s390 when `CONFIG_KASAN` is enabled: scale shift 3, shadow size derived from `_REGION1_SHIFT`, and start/end from `CONFIG_KASAN_SHADOW_OFFSET`. This is architecture address-space layout metadata, not runtime logic. Study together with s390 virtual layout because the formulas assume top-level region sizing.

## `sources/bpf-next/arch/s390/include/asm/kdebug.h`
Small crash/debug ABI header. It defines `enum die_val` reasons and declares the non-returning `die(struct pt_regs *, const char *)`. Integration is generic kernel die/oops handling; no inline behavior beyond the reason code set.

## `sources/bpf-next/arch/s390/include/asm/kexec.h`
s390 kexec/kdump contract header. It sets memory limits, GFP policy, crashkernel alignment (`HPAGE_SIZE`), `KEXEC_ARCH`, the `s390_load_data` staging struct, relocation APIs, `kimage_arch` storage, and config-gated hooks for crash resource protection and `kexec_file` relocation/add-cleanup. Integration spans IPL reporting, signature verification, relocation processing, and crash dump teardown; risks are strong ABI coupling to 31-bit control-memory limits and architecture-specific loader flows.

## `sources/bpf-next/arch/s390/include/asm/kfence.h`
Arch KFENCE pool setup: `arch_kfence_init_pool()` converts the pool to 4K mappings via `set_memory_4k()`, and `kfence_protect_page()` toggles mapping by calling `__kernel_map_pages()` on the backing `struct page`. `arch_kfence_test_address(addr)` masks to page base. Integration is with page-size conversion on s390; risk is that KFENCE assumes page-granular protection regardless of larger default mappings.

## `sources/bpf-next/arch/s390/include/asm/kmsan.h`
s390 KMSAN hooks for lowcore-aware metadata lookup and safe `virt_addr_valid()` probing. `arch_kmsan_get_meta_or_null()` special-cases lowcore addresses because multiple lowcores share one struct-page view and adjusts via `lowcore_ptr[raw_smp_processor_id()]`; `kmsan_virt_addr_valid()` disables preemption to avoid RCU/scheduler recursion. Integration is with lowcore, KMSAN metadata, and MM validation; primary risk is recursion/aliasing around lowcore and deliberately weakened scheduling guarantees under instrumentation.

## `sources/bpf-next/arch/s390/include/asm/kprobes.h`
Defines s390 kprobes instruction model. It declares breakpoint encoding (`0x0002`), fixup classification constants, probe validation helpers, and under `CONFIG_KPROBES` exposes arch-specific instruction copies, per-CPU kprobe control block state, fault handling, and slot semantics. Integration is with ptrace/task-stack/ctlreg save-restore; risks are instruction-length/fixup correctness on variable-format s390 opcodes and precise interrupt/control-register restoration.

## `sources/bpf-next/arch/s390/include/asm/kvm_host.h`
Main s390 KVM host header: requests, vCPU/VM stats, program-interruption codes, guest interrupt priority ordering, local/float interrupt queues, debug state, crypto control blocks, GISA/GIB/GISA interrupt state, PV state, VM-wide architecture state, and numerous inline stubs/capability flags. Important symbols include `KVM_REQ_*`, `enum irq_types`, `struct kvm_vcpu_arch`, `struct kvm_arch`, `sie64a()`, GISC registration, async page-fault hooks, and zPCI KVM hook integration. This is the core integration surface between generic KVM, s390 SIE virtualization, MMU/gmap, crypto/AP, PV/UV, GISA interrupting, and zPCI passthrough; main study risks are concurrency around interrupt lists/locks, packed feature bitmaps, and hidden ABI coupling to the SIE block layout defined in `kvm_host_types.h`.

## `sources/bpf-next/arch/s390/include/asm/kvm_host_types.h`
Defines the exact low-level KVM/SIE binary layouts: BSCA/ESCA entries, IPTE control, utility bits, machine-check volatile info, the massive packed/aligned `struct kvm_s390_sie_block`, ITDB, and full `struct sie_page`. This is ABI-critical memory shared with the hardware SIE instruction, with many offset comments and bit definitions (`ICPT_*`, `ECA_*`, `ECB*`, `CPUSTAT_*`, CR masks). Integration is direct with `kvm_host.h`, lowcore/machine check handling, PV handles, and hardware interception flow; the major risk is any field-order, size, or alignment drift, because this header is effectively hardware protocol rather than normal C structure design.

## `sources/bpf-next/arch/s390/include/asm/kvm_para.h`
Implements KVM hypercall wrappers for s390 using `diag 0x500` and a register calling convention matching s390 ABI plus `r1` as hypercall number and `r7` as a sixth argument. Macro-generated `kvm_hypercall0`..`kvm_hypercall6` increment diag stats and invoke `__kvm_hypercall*`, while feature/hint queries all return fixed values (`available=1`, no feature bits, no paused flag). Integration is with paravirt guests and `asm/diag.h`; study risk is inline-asm register constraint correctness because the ABI is encoded entirely in macros.

## `sources/bpf-next/arch/s390/include/asm/linkage.h`
Very small assembly-linkage helper that defines function alignment as `.balign CONFIG_FUNCTION_ALIGNMENT, 0x07`. The fill byte `0x07` matters for emitted padding in s390 text. Integration is with assembly files and compiler-generated alignment expectations.

## `sources/bpf-next/arch/s390/include/asm/lowcore.h`
Defines the packed 8KB `struct lowcore`, the per-CPU low-memory architecture anchor for interrupt old/new PSWs, timers, stacks, task pointers, softirq/preempt fields, save areas, machine-check state, IPL/os-info pointers, and more. `get_lowcore()` and assembly macros `GET_LC`/`STMG_LC` use `ALTERNATIVE` patching to support relocated lowcore via `MFEATURE_LOWCORE`; `set_prefix()` programs the prefix register. Integration is pervasive across s390 arch code; risks are extreme ABI/layout sensitivity, dual access mode (address 0 vs alternate address), and reliance on fixed offsets from both C and assembly.

## `sources/bpf-next/arch/s390/include/asm/maccess.h`
Declaration header for copying from real memory / crash memory. Exposes `memcpy_real_iter()`, `memcpy_real()`, `copy_oldmem_kernel()` under crash dump, and globals describing a temporary real-memory mapping area. Integration is with crash dump and low-level MM; no inline algorithm is shown here.

## `sources/bpf-next/arch/s390/include/asm/machine.h`
Runtime machine-feature bitmap definitions and helpers. It assigns `MFEATURE_*` indices, exposes `machine_features[1]`, provides set/clear/test helpers, and uses `ALTERNATIVE` in `__test_machine_feature_constant()` so constant feature checks can compile to patched branches. Integration is with any site needing fast feature tests (`machine_has_vm/kvm/lpar/...`); risk is the small fixed bitmap size and silent no-op behavior if callers use out-of-range feature numbers.

## `sources/bpf-next/arch/s390/include/asm/march.h`
Compile-time ISA feature exposure based on Kconfig: always `MARCH_HAS_Z10_FEATURES`, with optional `Z196`..`Z17` macros when enabled and not building the decompressor. This header gates inline asm choices elsewhere, especially percpu atomics. Study note: it is purely compile-time capability, distinct from runtime `machine.h`.

## `sources/bpf-next/arch/s390/include/asm/mem_encrypt.h`
Declaration-only interface for changing page encryption state: `set_memory_encrypted()` and `set_memory_decrypted()`. Integration likely ties into protected virtualization or UV memory ownership, but no policy or metadata is visible here.

## `sources/bpf-next/arch/s390/include/asm/mmu.h`
Defines `mm_context_t` for s390: attach mask, flush accounting, gmap list/ASCEs, vDSO base, protected guest count, and `allow_cow_sharing`. This is the per-`mm_struct` architecture state that underpins ASCE switching, KVM/gmap sharing, and secure-guest policy. Risk/study focus: `protected_count` and `allow_cow_sharing` materially affect page-table and zeropage behavior elsewhere.

## `sources/bpf-next/arch/s390/include/asm/mmu_context.h`
Implements context creation and ASCE switching. `init_new_context()` initializes the lock/list/masks, chooses 3/4/5-level table format from `asce_limit`, seeds the top-level table, and constructs `mm->context.asce`; `switch_mm_irqs_off()`, `finish_arch_post_lock_switch()`, and `activate_mm()` manipulate lowcore `user_asce` plus control registers 1 and 7. Integration is with TLB flush machinery, lowcore, and thread flags like `TIF_ASCE_PRIMARY`; risk is ordering around `flush_count`, irq disabling, and CR1/CR7 programming.

## `sources/bpf-next/arch/s390/include/asm/module.h`
s390 module-loader metadata. `mod_arch_specific` tracks GOT/PLT offsets/sizes, per-symbol GOT/PLT info, and ftrace hotpatch trampoline reservation when enabled; `find_section()` scans ELF section headers by name. Integration is with module relocation/ftrace plumbing; risk centers on loader-maintained offsets and trampoline allocation matching linker reservations from `ftrace.lds.h`.

## `sources/bpf-next/arch/s390/include/asm/msi.h`
Defines `arch_is_isolated_msi()` as always true, with a comment explaining this is a workaround because s390 does not use `irq_domain` in the normal way. The note explicitly says isolation is weaker than ARM/x86 because userspace can trigger MSI for kernel devices within the same GISA. Study focus is on that security/isolation caveat, not on API complexity.

## `sources/bpf-next/arch/s390/include/asm/nmi.h`
Machine-check/NMI definitions: MCIC bit masks, decoded `union mci`, MCESA sizing/origin rules, `struct mcesa`, and machine-check allocation/handling APIs. Integration is with lowcore machine-check save areas and `pt_regs` dispatch. Risk is again ABI rigidity plus the need to preserve valid-register bits correctly when interpreting or saving machine-check context.

## `sources/bpf-next/arch/s390/include/asm/nospec-branch.h`
Branch speculation control interface. It exposes `nospec_disable`, `nobp`, helpers to decide whether no-branch-prediction is enabled (`test_facility(82)` gated), initialization/revert hooks, and declarations for indirect-branch trampolines `__s390_indirect_jump_r1`..`r15`. Integration is with expoline/thunk assembly and facility detection; risk is config/runtime interaction between compiler-generated expolines and `nospec_disable`.

## `sources/bpf-next/arch/s390/include/asm/nospec-insn.h`
Assembler macros implementing expoline thunks and annotation of indirect branches. Under `CC_USING_EXPOLINE`, it creates COMDAT thunk bodies or extern declarations, decodes register operands into specific thunk targets, and records branch sites in `.s390_indirect_branches`; otherwise `BR_EX`/`BASR_EX` fall back to raw branch instructions. Integration is with compiler-generated no-spec patterns and external thunk export; the main study risk is macro complexity around register decoding and the exact emitted sections/symbol visibility.

## `sources/bpf-next/arch/s390/include/asm/numa.h`
Single arch NUMA setup hook: `numa_setup()` is real only under `CONFIG_NUMA`, otherwise an empty inline stub. Integration is entirely configuration-driven. No topology data structures are defined here.

## `sources/bpf-next/arch/s390/include/asm/os_info.h`
Defines the in-memory OS info block ABI used for crash/reboot tooling. `struct os_info` and `struct os_info_entry` are packed, versioned, checksummed, and indexed by constants like `OS_INFO_VMCOREINFO`, `OS_INFO_REIPL_BLOCK`, `OS_INFO_IMAGE_START`, etc.; helper APIs add data/values and expose old-kernel entries during crash dump. Integration is with lowcore `os_info`, crashkernel metadata, and dump tooling; risk is external-consumer ABI stability and checksum maintenance.

## `sources/bpf-next/arch/s390/include/asm/page-states.h`
Wraps the ESSA instruction for page state management (CMMA/page volatility tracking). It defines command numbers, global `cmma_flag`, raw `essa()` inline asm, and helpers to set unused/stable states, with `__arch_set_page_nodat()`/`__arch_set_page_dat()` acting only when CMMA is active. Integration is with memory state management and possibly virtualization migration; risk is that behavior changes materially with `cmma_flag` values 0/1/2.

## `sources/bpf-next/arch/s390/include/asm/page.h`
Foundational page/physical-memory header: hugepage sizing, storage key operations, page copy/clear, strong vs weak page-table typedefs, `__pa/__va` and KASLR/identity-base handling, folio/page conversions, and vm layout globals. Notable architecture-specific pieces are storage-key primitives (`sske`, `iske`, `rrbe`), `copy_page()` using `mvcl` with cache-bypass padding, and `struct vm_layout` carrying identity/KASLR offsets. Integration is everywhere in MM and low-level memory translation; primary risks are KASLR-dependent address translation correctness and mixing decompressor vs full-kernel `__pa/__va` rules.

## `sources/bpf-next/arch/s390/include/asm/pai.h`
Processor Activity Instrumentation support, mainly for crypto/NNPA counters. `qpaci()` queries counter capabilities via a raw instruction, static key `pai_key` gates runtime overhead, and `pai_kernel_enter()/exit()` toggle a kernel-offset bit in lowcore `ccd` only on user<->kernel transitions with perf enabled. Integration is with perf events, lowcore counter designation, and user-mode checks; risk is subtle correctness around nesting and ensuring only user-originated samples flip the kernel offset.

## `sources/bpf-next/arch/s390/include/asm/pci.h`
Top-level zPCI architecture header. It defines bus/device minima, core `struct zpci_bus` and `struct zpci_dev`, function measurement block formats, resource/BAR/MMIO state, DMA/IOMMU/MSI/hotplug hooks, sysfs groups, and many lifecycle APIs for enable/disable/scan/reset/query. Integration spans CLP firmware queries, PCI core, IOMMU, KVM passthrough, MSI domains, and debugfs; risks include large mutable device state under multiple locks (`state_lock`, `dom_lock`, `kzdev_lock`, `fmb_lock`) and the fact that zPCI semantics differ substantially from generic PCI assumptions.

## `sources/bpf-next/arch/s390/include/asm/pci_clp.h`
Defines the firmware CLP request/response ABI for PCI discovery and control. It contains packed request/response layouts for list/query/set operations, function-handle list entries, MIO info, group properties, utility strings, and return-code constants like `CLP_RC_SETPCIFN_*`. Integration is firmware-facing and consumed by zPCI probing code; risk is binary layout exactness and endianness/bitfield interpretation in packed CLP blocks.

## `sources/bpf-next/arch/s390/include/asm/pci_debug.h`
Thin debug wrapper around `asm/debug.h`. `zpci_dbg()` emits formatted events, `zpci_err()` truncates text into a 16-byte buffer before logging, and hex dump helpers send raw events. Integration is with zPCI diagnostics; notable risk is deliberate truncation in `zpci_err()` which can hide detail.

## `sources/bpf-next/arch/s390/include/asm/pci_dma.h`
Defines zPCI I/O translation-anchor/table/page-table format constants used by the s390 IOMMU path. Important pieces are IOTA data types and flags, region/segment/page table geometry, valid/protected bits, and `struct zpci_iommu_ctrs` for mapping/RPCIT counters. Integration is with DMA address translation and refresh operations; risk is heavy hardware-format coupling and multiple table-size/shift constants that must stay mutually consistent.

## `sources/bpf-next/arch/s390/include/asm/pci_insn.h`
Instruction-level zPCI operations and control-block layouts. It declares PCI instruction status/condition codes, load/store address-space IDs, modify-function-control opcodes, the packed `struct zpci_fib`, interruption-information block formats, static key `have_mio`, and low-level helpers like `zpci_mod_fc()`, `zpci_load()`, `zpci_store()`, `zpci_set_irq_ctrl()`. Integration is the lowest software layer above zPCI hardware instructions; risk is exact bitfield layout and duplicate `ZPCI_FIB_FC_*` macro definitions, which are harmless but noisy.

## `sources/bpf-next/arch/s390/include/asm/pci_io.h`
Implements typed zPCI MMIO accessors and generic memcpy/set-over-MMIO helpers. It defines the iomap address encoding scheme (`ZPCI_IOMAP_*`), request packing, single-value `zpci_read_*`/`zpci_write_*`, block-vs-single write selection, boundary-aware chunk sizing (`zpci_get_max_io_size()`), and buffered `zpci_memset_io()`. Integration is with `pci_insn.h` low-level load/store and `io.h` redirections; key risks are 4K boundary rules, maximum transfer sizes, and dynamically allocating temporary memory for memset.

## `sources/bpf-next/arch/s390/include/asm/percpu.h`
s390-specific percpu access implementation using lowcore `percpu_offset`. `arch_raw_cpu_ptr()` uses `ALTERNATIVE` lowcore addressing, small-width this_cpu ops fall back to cmpxchg loops, and z196+ builds use specialized instructions (`laa`, `laag`, `lan`, `laog`, etc.) for 4/8-byte operations; cmpxchg/xchg helpers disable preemption around accesses. Integration is with lowcore, cmpxchg, and compile-time `MARCH_HAS_Z196_FEATURES`; risk is instruction-selection complexity and the assumption that preemption disable is sufficient synchronization for all local operations.

## `sources/bpf-next/arch/s390/include/asm/perf_event.h`
s390 perf arch definitions: PMU state flags, sysfs event-attribute helper macros, perf callback declarations, `perf_arch_bpf_user_pt_regs`, and `perf_arch_fetch_caller_regs()` which synthesizes caller regs from the current frame. Dependencies include `struct stack_frame` for stack-pointer derivation and generic perf/event sysfs. Risk/study note: sampled register snapshots are intentionally partial/minimal, so consumers must not assume a fully populated register set.

## `sources/bpf-next/arch/s390/include/asm/pfault.h`
Simple config-gated pfault wrapper: real init/fini are called only when `CONFIG_PFAULT` is enabled, else init returns `-EOPNOTSUPP`. This isolates generic callers from config conditionals. No state is defined here.

## `sources/bpf-next/arch/s390/include/asm/pgalloc.h`
Page-table allocation helpers for s390’s CRST/page-table hierarchy. It declares core alloc/free entry points, provides inline constructors for pgd/p4d/pud/pmd/pte levels with correct empty-entry initialization and ptdesc constructors, defines populate helpers using physical addresses, and exposes vmem/base-ASCE allocation utilities. Integration is with `mm_context` sizing (`asce_limit`), `pgtable.h` entry formats, and generic pagetable lifecycle; risk is level-folding awareness and matching alloc/free paths to the correct constructor/destructor.

## `sources/bpf-next/arch/s390/include/asm/pgtable.h`
Primary s390 page-table semantics header. It defines hardware/software PTE bits, region/segment entry formats, ASCE fields, address-space geometry, folding rules, protection constants, all present/none/swap/leaf/query helpers, PTE/PMD/PUD modification rules, TLB/dat invalidation primitives (`ipte`, `idte`, `rdp`, `cspg`, `crdte`), transparent hugepage hooks, swap-entry encoding for both PTEs and RSTEs, and virtual-mapping helpers. Integration spans the entire MM subsystem plus UV/protected guests, KMSAN, THP, hugetlb, page-table check, and VMALLOC/module layout; the biggest risks are the nontrivial present/invalid semantics, config-dependent secure-page teardown paths, and the large amount of inline hardware-facing logic that must stay consistent with s390 DAT rules.

## `sources/bpf-next/arch/s390/include/asm/physmem_info.h`
Early physical-memory discovery metadata. `struct physmem_info` stores detected online ranges, reserved ranges by type, usable limits, and source provenance; iterators walk usable, all-online, per-type reserved, or all reserved ranges, and helper functions expose source/type names. Integration is with boot memory detection, reserved-region accounting, and address translation via `__va` for chained reserved blocks; risk is early-boot lifetime of chained reserved blocks and 64-bit-to-`unsigned long` truncation assumptions on this architecture.

## `sources/bpf-next/arch/s390/include/asm/pkey.h`
In-kernel API for converting key blobs to protected keys. Main symbol is `pkey_key2protkey()` with output length/type and execution flags `PKEY_XFLAG_NOMEMALLOC` and `PKEY_XFLAG_NOCLEARKEY`. Integration is with the s390 pkey driver and crypto users that may forbid allocation during key derivation; risk is that callers must honor the no-allocation contract to avoid hidden I/O/memory activity in sensitive contexts.

## `sources/bpf-next/arch/s390/include/asm/pnet.h`
Single helper declaration for querying a PNET ID by device port: `pnet_id_by_dev_port()`. This is a small device/network identification bridge with no visible state. Study note: semantics depend entirely on external implementation.

## `sources/bpf-next/arch/s390/include/asm/preempt.h`
s390 preemption count implementation stored in lowcore. It folds `NEED_RESCHED` into the MSB (`PREEMPT_NEED_RESCHED`) so decrement-to-zero indicates both preemptible and resched-needed, provides lowcore-aware `preempt_count()`, atomic add/sub/set helpers, flag manipulation, and `should_resched()` against a target offset. Integration is with lowcore, atomic ops, `MFEATURE_LOWCORE`, and dynamic preemption hooks; risk is the inverted-resched-bit design, which is efficient but easy to misread when debugging counts.

## `sources/bpf-next/arch/s390/include/asm/processor.h`
Broad CPU/thread architecture header. It defines per-CPU flag bits, `struct pcpu`, CPU-ID/timer helpers, task stack/layout constants, stack poisoning, `struct thread_struct` with FP/PER/RI/GS/pfault fields, thread-start macros, PSW load/extract helpers, machine-check mask helpers, wait-state entry, and miscellaneous CPU instructions (`stap`, `ecag`, `spka`, `bpon`). Integration is with scheduler, ptrace, FPU, guarded storage, runtime instrumentation, fault handling, and lowcore; risks are the many architecture instruction wrappers and the mixture of task ABI, lowcore state, and PSW manipulation in one surface.

## `sources/bpf-next/arch/s390/include/asm/ptrace.h`
Defines s390 pt_regs and ptrace-visible execution state. It includes pt_regs flag bits (`PIF_*`), PSW32/64 masks, `struct pt_regs`, PER register/event structures, helpers for setting/testing pt_regs flags, user/kernel mode checks, IP/stack/register accessors, kernel-stack argument extraction, and register-name/offset query APIs. Integration is with syscall tracing, ftrace full-regs tagging, KVM guest-fault marking, PER debugging, and generic ptrace; risk is that `pt_regs` is both ABI and internal interrupt frame, so field changes are extremely constrained.

## `sources/bpf-next/arch/s390/include/asm/purgatory.h`
Minimal kexec purgatory hook: declares `verify_sha256_digest()`. Integration is with `linux/purgatory.h` and the s390 kexec file-loading path. No inline behavior or extra state appears here.

## `sources/bpf-next/arch/s390/include/asm/qdio.h`
Large packed ABI header for QDIO queues and buffers. It defines queue counts/sizes, `qdr`, `qib`, `slib`, `slsb`, `qaob`, SBAL element formats/flags, queue capability flags, `qdio_ssqd_desc`, callback type `qdio_handler_t`, error codes, initialization struct, and the full procedural API for allocate/establish/activate/inspect/add/shutdown/free. Integration is with CCW devices, DMA64 channel I/O, thin interrupts, and storage list buffer management; risk is high because almost every struct is packed/aligned to hardware expectations and buffer-state flags encode protocol semantics.

## `sources/bpf-next/arch/s390/include/asm/runtime-const.h`
Implements runtime patchable constants by emitting fixup records into dedicated sections. `runtime_const_ptr()` and `runtime_const_shift_right_32()` place placeholder immediates and record offsets, `runtime_const_init()` resolves section bounds, and fixup helpers patch pointer halves or shift immediates via `s390_kernel_write()`. Integration is with early runtime patching/build sections, and the major study point is that this is self-modifying kernel text/data machinery with strict instruction-format assumptions.
