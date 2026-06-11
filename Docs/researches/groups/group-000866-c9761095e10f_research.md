## `sources/bpf-next/arch/s390/include/asm/runtime_instr.h`
Kernel-side wrapper around the runtime-instrumentation control block defined in the UAPI header. `save_ri_cb()`/`restore_ri_cb()` delegate to `store_runtime_instr_cb()`/`load_runtime_instr_cb()`, use `runtime_instr_empty_cb` as a reset fallback, and expose `runtime_instr_release(struct task_struct *)`; null checks are the only guard, so lifetime and task-switch ordering matter.

## `sources/bpf-next/arch/s390/include/asm/rwonce.h`
Adds an s390-specific `READ_ONCE_ALIGNED_128(x)` using `lpq` for aligned 128-bit concurrent loads, then falls back to `asm-generic/rwonce.h` for the rest. The macro hard-fails size mismatches with `BUILD_BUG_ON` and documents a specification exception risk on misalignment, so alignment is part of the ABI contract.

## `sources/bpf-next/arch/s390/include/asm/schid.h`
Tiny helper layer over `uapi/asm/schid.h` for `struct subchannel_id`. `init_subchannel_id()` zeroes and forces `one = 1`, while `schid_equal()` does a raw `memcmp`; this is simple and layout-dependent, so packed-field stability in the UAPI struct is essential.

## `sources/bpf-next/arch/s390/include/asm/sclp.h`
Large SCLP interface header defining buffer sizes, capability/state structs (`sclp_info`, `sclp_core_info`, SCCB/event-buffer layouts), and the early/normal SCLP function surface. Dependencies include `linux/uio.h`, `asm/chpid.h`, and `asm/cpu.h`; integration spans early boot discovery, console output, CPU/core/chp/AP/PCI management, and HSA access, with packed bitfields and fixed-size SCCB layouts making ABI correctness the main study point.

## `sources/bpf-next/arch/s390/include/asm/scsw.h`
Defines the command-mode, transport-mode, and EADM subchannel status word layouts plus many validity/accessor helpers that normalize mode-specific field access. It depends on CSS/CIO/DMA headers and is clearly central to channel-I/O status decoding; a notable visible risk is `#define SNS_CMD_REJECT SNS0_CMD_REJEC`, which appears to reference a misspelled macro name and would break users of that alias.

## `sources/bpf-next/arch/s390/include/asm/seccomp.h`
Architecture seccomp glue mapping the mandatory seccomp-visible syscall numbers to s390 syscall numbers and declaring native arch metadata (`AUDIT_ARCH_S390X`, `NR_syscalls`, `"s390x"`). It mostly delegates to `asm-generic/seccomp.h`; study it alongside syscall numbering because both 64-bit and `_32` aliases are explicitly wired here.

## `sources/bpf-next/arch/s390/include/asm/sections.h`
Adds s390 boot-data section annotations on top of `asm-generic/sections.h`. `__bootdata(var)` and `__bootdata_preserved(var)` place symbols into per-variable subsections that are later merged deterministically, so decompressor/kernel layout identity is a key integration constraint.

## `sources/bpf-next/arch/s390/include/asm/set_memory.h`
Defines flag bits and inline wrappers around `__set_memory()` for RO/RW/NX/X/4K transitions, plus direct-map helpers. It exposes both page-count APIs and pointer-range `__set_memory_*` forms for very large regions; note the comment that the pointer-range form exists partly to avoid >8TB limitations in the integer-count variant.

## `sources/bpf-next/arch/s390/include/asm/setup.h`
Boot/setup header containing fixed offsets (`PARMAREA`, startup offsets), `struct parmarea`, console-mode globals/macros, kdump/oldmem data, and low-level helpers like `gen_lpswe()`. Dependencies on `asm/lowcore.h`, `uapi/asm/setup.h`, and build-time assertions show this is part of the early boot ABI surface, where the hard-coded memory map and small-address `gen_lpswe()` check are the main study points.

## `sources/bpf-next/arch/s390/include/asm/signal.h`
Kernel-private signal glue that reuses the UAPI signal definitions and binds `_NSIG*` sizing to `asm/sigcontext.h`. It defines kernel `sigset_t`/`old_sigset_t` and advertises `__ARCH_HAS_SA_RESTORER`; the important integration detail is that signal-set sizing is derived from sigcontext, not independently chosen.

## `sources/bpf-next/arch/s390/include/asm/sigp.h`
Defines SIGP order/condition/status constants and two inline wrappers around the `sigp` instruction: low-level `____pcpu_sigp()` and filtered `__pcpu_sigp()`. It depends on `asm/asm.h` and `union register_pair`; the wrapper only stores status back when the condition code is `SIGP_CC_STATUS_STORED`, so callers must respect that contract.

## `sources/bpf-next/arch/s390/include/asm/skey.h`
Declares storage-key region metadata, linker-section emission via `SKEY_REGION`, and lazy initialization through `skey_regions_initialize()`. It depends on `asm/rwonce.h`; the main risk is section-based metadata correctness, since the runtime only gates initialization on a once-read flag.

## `sources/bpf-next/arch/s390/include/asm/smp.h`
Core SMP interface exposing lowcore-based `raw_smp_processor_id()`, SIGP-backed stop/yield helpers, CPU capacity/polarization hooks, and bringup/shutdown prototypes. Dependencies include processor/lowcore/machine/SIGP headers; the integration role is broad CPU orchestration, and `smp_stop_cpu()` is intentionally a non-returning busy-stop loop.

## `sources/bpf-next/arch/s390/include/asm/softirq_stack.h`
Minimal CONFIG-gated helper to run `__do_softirq` on the per-CPU async stack using `call_on_stack()`. It depends on `asm/lowcore.h` and `asm/stacktrace.h`; the study point is that stack-switch mechanics are shared with the generic stacktrace helper macros.

## `sources/bpf-next/arch/s390/include/asm/sparsemem.h`
Provides s390 sparsemem constants (`SECTION_SIZE_BITS`, `MAX_PHYSMEM_BITS`) and CONFIG_NUMA stubs for node selection. The visible NUMA helpers currently always return `0`, so this file is either a placeholder or intentionally architecture-flat at this layer.

## `sources/bpf-next/arch/s390/include/asm/spinlock.h`
Implements s390 spinlocks/rwlocks using lowcore lock values, atomic cmpxchg/add primitives, and alternative instructions. It exposes wait/relax hooks and fast inline lock/unlock paths; notable details are the lowcore-derived owner value and the architecture-specific unlock sequence using `mvhhi` plus optional facility 49 instruction.

## `sources/bpf-next/arch/s390/include/asm/spinlock_types.h`
Defines the raw lock storage types: `arch_spinlock_t { int lock; }` and `arch_rwlock_t { int cnts; arch_spinlock_t wait; }`. This is small but important because the algorithm in `spinlock.h` depends on exact integer layouts and zero-initialized unlocked states.

## `sources/bpf-next/arch/s390/include/asm/stackprotector.h`
Boot-time stack canary initialization for s390: copy `get_random_canary()` into both `current->stack_canary` and lowcore `stack_canary`. Dependency on `current.h`/`lowcore.h` shows the canary is mirrored into CPU-local lowcore state, not just task state.

## `sources/bpf-next/arch/s390/include/asm/stacktrace.h`
Defines user/kernel stack frame layouts, stack classification (`enum stack_type`), address checks, stack-pointer helpers, and two major call helpers: `call_on_stack()` and `call_nodat()`. This header is central for unwinding, alternate-stack execution, and DAT-off calls; packed stack layout assumptions, register-clobber macros, and explicit no-stack use in `call_nodat()` are the main risk/study areas.

## `sources/bpf-next/arch/s390/include/asm/stp.h`
Contains STP-related packed interrupt and information-block structures plus a notifier for epoch-delta updates. Integration appears to be machine-check and time-sync handling; the many packed bitfields mean binary layout fidelity matters more than algorithmic logic here.

## `sources/bpf-next/arch/s390/include/asm/string.h`
s390 string/memory primitive declarations and inline asm implementations for selected operations when sanitizers/fortify permit. It conditionally exposes optimized `memchr`, `memscan`, `strcat`, `strlen`, `strnlen`, and typed memset helpers, so the main study axis is how KASAN/KMSAN/FORTIFY change which symbols are inline vs external.

## `sources/bpf-next/arch/s390/include/asm/syscall.h`
Architecture syscall introspection/mutation helpers for tracing and a family of inline `syscall0`..`syscall6` wrappers issuing `svc 0`. It depends on `pt_regs` layout (`int_code`, `gprs`, `orig_gpr2`) and audit arch constants; key integration points are ptrace/seccomp/audit hooks and the explicit use of `PIF_SYSCALL_RET_SET` when forcing return values.

## `sources/bpf-next/arch/s390/include/asm/syscall_wrapper.h`
Hooks the generic syscall-definition machinery into s390 register extraction. `SC_S390_REGS_TO_ARGS` maps `orig_gpr2` and `gprs[3..7]`, `SYSCALL_DEFINE0`/`__SYSCALL_DEFINEx` create `__s390x_sys_*` entry points, and the main study note is that the first syscall argument is special-cased through `orig_gpr2`.

## `sources/bpf-next/arch/s390/include/asm/sysinfo.h`
Wraps the `stsi` instruction and declares many system/topology information block formats for levels 1/2/3/15, plus service-level registration hooks. It is an ABI-heavy description header used for machine, LPAR, VM, and topology discovery; packed layout, bitfield interpretation, and the `stsi()` condition-code convention are the critical details.

## `sources/bpf-next/arch/s390/include/asm/text-patching.h`
Very small text-patching support header: `sync_core()` serializes with `bcr_serialize()`, and external `text_poke_sync*()` hooks are declared. Its role is instruction-stream coherence around live patching or alternatives.

## `sources/bpf-next/arch/s390/include/asm/thread_info.h`
Defines s390 thread stack sizing, `struct thread_info`, and architecture-specific TIF bits. The struct is intentionally tiny and cacheline-minded, and the TIF set shows s390-specific exit-to-user concerns like guarded storage, PER traps, and branch-predictor isolation for guests.

## `sources/bpf-next/arch/s390/include/asm/timex.h`
Comprehensive TOD/PTFF timekeeping header with TOD unions, clock/timer instructions, PTFF query blocks, monotonic conversion helpers, and tick enable/disable helpers. Dependencies on lowcore/machine/preemption show it sits at the core of timekeeping, and the monotonic helpers explicitly rely on preemption exclusion because `tod_clock_base` can change under `stop_machine`.

## `sources/bpf-next/arch/s390/include/asm/tlb.h`
s390-specific `mmu_gather` integration describing the strict invalidate-then-update rule for active page tables and providing table/page free helpers. It depends on `tlbflush.h` and generic TLB code; the notable design point is that s390 does not delay rmap removal here and marks mm/context state so lazy flush can happen later.

## `sources/bpf-next/arch/s390/include/asm/tlbflush.h`
Implements local, ASCE-specific, global, and lazy mm/kernel TLB flush paths using `ptlb`, `idte`, and `cspg`. The header encodes the architecture’s expensive flush semantics, including `gmap_asce` handling and a `flush_count`/CPU-mask protocol around mm context state.

## `sources/bpf-next/arch/s390/include/asm/topology.h`
Scheduler-topology surface for s390: `cpu_topology_s390`, topology accessor macros, update/init hooks, and fallback stubs when `CONFIG_SCHED_TOPOLOGY` is off. NUMA mappings are stubbed to node 0 in this file, so the visible role is mostly CPU hierarchy and polarization/capacity exposure to the scheduler.

## `sources/bpf-next/arch/s390/include/asm/tpi.h`
Defines packed/aligned TPI result formats for normal I/O and adapter-I/O interruptions. It is a pure binary-layout header whose main study value is understanding how `struct subchannel_id`, ISC, type, and adapter flags are encoded.

## `sources/bpf-next/arch/s390/include/asm/trace/ap.h`
Tracepoint definitions for AP queue enqueue/dequeue events. It uses one event class for `s390_ap_nqap` and `s390_ap_dqap`; integration is performance tracing at the firmware queue boundary with `card`, `dom`, `status`, and `psmid` as correlation fields.

## `sources/bpf-next/arch/s390/include/asm/trace/diag.h`
Defines `TRACE_EVENT(s390_diagnose)` plus a `trace_s390_diagnose_norecursion()` helper that compiles to a stub without tracepoints. The important detail is that it isolates diagnose tracing from recursion concerns while keeping a simple U16 diagnose-number payload.

## `sources/bpf-next/arch/s390/include/asm/trace/hiperdispatch.h`
Two tracepoints for hiperdispatch-related work and domain rebuild decisions. The visible role is scheduler/capacity observability through steal percentage and high-capacity core-count transitions.

## `sources/bpf-next/arch/s390/include/asm/trace/zcrypt.h`
Defines request/reply tracepoints for the zcrypt stack and a small symbolic type table. Correlation happens through the local request-buffer pointer and AP identifiers (`card`, `dom`, `psmid`); this is clearly performance/flow tracing rather than a detailed failure-reporting ABI.

## `sources/bpf-next/arch/s390/include/asm/types.h`
Kernel-private extension over `uapi/asm/types.h` adding `union register_pair` as a 128-bit even/odd register view. This is a low-level helper used by inline asm wrappers such as SIGP.

## `sources/bpf-next/arch/s390/include/asm/uaccess.h`
Major s390 user-access implementation header covering `raw_copy_{from,to}_user`, keyed copies, `get_user`/`put_user`, string helpers, clear-user, kernel nofault copies, and keyed cmpxchg primitives. It leans heavily on `mvcos`, exception-table macros, and instrumentation hooks; the main risks are page-chunk retry semantics, fault-fixup correctness, and the many compiler-feature-dependent asm-goto variants.

## `sources/bpf-next/arch/s390/include/asm/unistd.h`
Architecture syscall-policy header importing UAPI numbers, defining `NR_syscalls`, and opting into many legacy syscall implementations with `__ARCH_WANT_*` flags. It is mostly configuration glue for generic syscall tables.

## `sources/bpf-next/arch/s390/include/asm/unwind.h`
Defines unwind state, return-address recovery through ftrace/rethook, and the public unwind API/macros. Integration is kernel stack walking for live tasks and inactive tasks; reliability/error bookkeeping is explicit, so consumers can distinguish “finished” from “unreliable”.

## `sources/bpf-next/arch/s390/include/asm/uprobes.h`
Minimal s390 uprobes architecture state: breakpoint opcode (`0x0002`), slot size, and saved instruction/PER metadata in `struct arch_uprobe`. The visible design is compact and instruction-size-specific, with 3-opcode scratch space for original/XOL instruction handling.

## `sources/bpf-next/arch/s390/include/asm/user.h`
Legacy core-dump/user-struct description matching what GDB expects, including `struct user_regs_struct` plus segment sizing and metadata. This is compatibility/ABI material; the big study note is that it documents an older “trad-core” view rather than current kernel internals.

## `sources/bpf-next/arch/s390/include/asm/uv.h`
Large Ultravisor interface header defining UVC command/feature IDs, dozens of packed control blocks, low-level `uv_call*()` wrappers, higher-level helpers (`uv_cmd_nodata`, `uv_list_secrets`, `uv_set_shared`, `uv_remove_shared`), and capability state in `uv_info`. Integration spans protected virtualization, secure storage, attestation, secret management, and dump flows; the strongest visible risk is that failed share/unshare calls intentionally panic because memory-sharing correctness is treated as a hard security boundary.

## `sources/bpf-next/arch/s390/include/asm/vdso-symbols.h`
Simple macro wrapper around generated vdso offsets: `VDSO_SYMBOL(tsk, name)` computes addresses from `mm->context.vdso_base`. The dependency on generated offsets means linker/build output defines this interface.

## `sources/bpf-next/arch/s390/include/asm/vdso.h`
Minimal VDSO configuration header declaring `vdso_getcpu_init()`, page count, and VDSO version string. This is build/runtime glue for the s390 VDSO surface.

## `sources/bpf-next/arch/s390/include/asm/vdso/clocksource.h`
Declares that the s390 VDSO supports `VDSO_CLOCKMODE_TOD`. It is purely configuration metadata for generic VDSO time code.

## `sources/bpf-next/arch/s390/include/asm/vdso/getrandom.h`
VDSO-side syscall fallback helper for `getrandom()` implemented via `syscall3(__NR_getrandom, ...)`. Dependencies on VDSO/syscall/page headers show this is a thin userspace-facing convenience path, not a true in-VDSO RNG implementation.

## `sources/bpf-next/arch/s390/include/asm/vdso/gettimeofday.h`
Defines s390 VDSO time capabilities, hardware counter extraction from TOD, and fallback syscall wrappers for `clock_gettime`, `gettimeofday`, and `clock_getres`. The key integration point is `vd->arch_data.tod_delta`, which shifts raw TOD into VDSO timekeeping space.

## `sources/bpf-next/arch/s390/include/asm/vdso/processor.h`
Defines VDSO-local `cpu_relax()` as a compiler barrier. This is intentionally minimal and avoids deeper kernel dependencies.

## `sources/bpf-next/arch/s390/include/asm/vdso/time_data.h`
Defines the s390-specific arch extension stored in VDSO time data: `struct arch_vdso_time_data { __s64 tod_delta; }`. This file is small but central to VDSO TOD normalization.

## `sources/bpf-next/arch/s390/include/asm/vdso/vsyscall.h`
Thin wrapper that includes `asm-generic/vdso/vsyscall.h` after declaring s390 VDSO prerequisites. Its role is composition rather than new logic.

## `sources/bpf-next/arch/s390/include/asm/vmalloc.h`
Empty architecture vmalloc header. The lack of content suggests no s390-specific vmalloc overrides are defined here.

## `sources/bpf-next/arch/s390/include/asm/vmlinux.lds.h`
Linker-script macros for `.boot.data` and `.boot.preserved.data`, mirroring the section annotations in `asm/sections.h`. Deterministic sorting by alignment then name is the visible strategy for decompressor/kernel layout identity.

## `sources/bpf-next/arch/s390/include/asm/vtime.h`
Per-CPU virtual-time accounting helpers updating lowcore timers across system, machine-check, and idle transitions. It depends on lowcore, CPU measurement, and idle state; the idle path’s comments show careful adjustment of `steal_timer` and multithreaded cycle accounting.

## `sources/bpf-next/arch/s390/include/asm/vtimer.h`
Declares a simple virtual CPU timer list structure and timer management API. It is an interface header; main study items are the timer fields (`expires`, `interval`, callback/data) and the huge `VTIMER_MAX_SLICE` bound.

## `sources/bpf-next/arch/s390/include/asm/word-at-a-time.h`
Provides s390 word-at-a-time zero-byte detection helpers and a fault-tolerant unaligned kernel-word load using exception-table zero-padding. It plugs into generic string/search code, with endianness/bit-order encoded in helpers like `find_zero()` and `zero_bytemask()`.

## `sources/bpf-next/arch/s390/include/uapi/asm/Kbuild`
UAPI build metadata marking `unistd_32.h` and `unistd_64.h` as generated headers. This is build-system input, relevant because syscall-number headers are not hand-maintained here.

## `sources/bpf-next/arch/s390/include/uapi/asm/auxvec.h`
Defines s390 auxv additions: `AT_SYSINFO_EHDR` and `AT_VECTOR_SIZE_ARCH`. This is a small userspace ABI header for ELF startup state.

## `sources/bpf-next/arch/s390/include/uapi/asm/bitsperlong.h`
Declares `__BITS_PER_LONG 64` and then includes the generic bitsperlong header. This fixes the user-visible data-model expectation for s390.

## `sources/bpf-next/arch/s390/include/uapi/asm/bpf_perf_event.h`
Maps perf/BPF user register type to `user_pt_regs` from `asm/ptrace.h`. The integration role is BPF program portability against the s390 pt_regs user ABI.

## `sources/bpf-next/arch/s390/include/uapi/asm/byteorder.h`
Declares s390 as big-endian via `linux/byteorder/big_endian.h`. This is foundational UAPI configuration for all mixed-width struct interpretation.

## `sources/bpf-next/arch/s390/include/uapi/asm/chpid.h`
Defines the packed `struct chp_id` and maximum channel-path ID. It is a tiny binary-layout dependency for CHSC/SCLP interfaces.

## `sources/bpf-next/arch/s390/include/uapi/asm/chsc.h`
UAPI ioctl interface for `/dev/chsc`, defining async/sync request areas, response blocks, several CHSC query/request payloads, and ioctl numbers. This is a large binary command surface where `CHSC_SIZE`-fixed buffers and nested packed layout are the main ABI concerns.

## `sources/bpf-next/arch/s390/include/uapi/asm/clp.h`
Defines the `/dev/clp` ioctl request format `struct clp_req` and `CLP_SYNC`. The visible API is simple: command bits, reserved field, and a userspace data pointer.

## `sources/bpf-next/arch/s390/include/uapi/asm/cmb.h`
Exports channel measurement block data to userspace and defines DASD ioctls for enable/disable/read. The ABI normalizes all counters/times to 64-bit values, with extended-format fields appended at the tail.

## `sources/bpf-next/arch/s390/include/uapi/asm/dasd.h`
Large DASD userspace ABI: device information structs, profiling/statistics, formatting/checking parameters, cache attribute control, EMC Symmetrix hooks, SNID data, and many ioctls. It is an especially compatibility-sensitive header because it mixes legacy and newer structs (`dasd_information_t` vs `dasd_information2_t`) and exposes many packed hardware-derived fields.

## `sources/bpf-next/arch/s390/include/uapi/asm/diag.h`
Userspace ioctl definitions for diagnose-related buffers (`diag324_pib`, `diag310_memtop`) and query ioctls. Small but binary-ABI-sensitive due to 64-bit fields and size-return ioctls.

## `sources/bpf-next/arch/s390/include/uapi/asm/fs3270.h`
Fullscreen 3270 ioctl definitions plus `struct raw3270_iocb` for model/geometry queries. This is straightforward device-control ABI for 3270 terminals.

## `sources/bpf-next/arch/s390/include/uapi/asm/guarded_storage.h`
Defines userspace guarded-storage control blocks (`gs_cb`, `gs_epl`), operation constants, and inline load/store helpers using raw instructions. The layout is packed and instruction-coupled, so field ordering is the critical study point.

## `sources/bpf-next/arch/s390/include/uapi/asm/hwctrset.h`
Userspace ioctl ABI for the CPU measurement counter-set device. It defines start/read structures with variable-length per-CPU/per-set data; versioning and buffer-sizing fields are central to safe userspace consumption.

## `sources/bpf-next/arch/s390/include/uapi/asm/hypfs.h`
Defines debugfs/hypfs binary interfaces for `diag_304` and `diag_0c`. The interesting part is the explicit packed header/data formats meant for user parsing rather than ioctl-by-field access.

## `sources/bpf-next/arch/s390/include/uapi/asm/ioctls.h`
Adds `FIOQSIZE` then includes generic ioctl definitions. This is a small extension point to the common ioctl namespace.

## `sources/bpf-next/arch/s390/include/uapi/asm/ipcbuf.h`
Defines `struct ipc64_perm` with s390-specific padding choices. The study note is that padding is intentional ABI space for 32-bit compatibility and future miscellaneous values.

## `sources/bpf-next/arch/s390/include/uapi/asm/ipl.h`
Large IPL parameter/report ABI defining parameter-list/report-list headers, block types, and packed payloads for FCP/NVMe/CCW/ECKD boot and component/certificate reporting. This is firmware-facing userspace ABI, so variable-length tails and fixed reserved regions are the main compatibility constraints.

## `sources/bpf-next/arch/s390/include/uapi/asm/kvm.h`
Very large KVM s390 UAPI covering storage keys, CMMA, memops, interrupt injection, PV commands, adapter operations, VM attributes, CPU model/subfunction state, guest debug, sync registers, and register IDs. It is the main virtualization ABI surface; the key study areas are packed command structs, feature-bit namespaces, and how sync state bundles architected CPU state into `struct kvm_sync_regs`.

## `sources/bpf-next/arch/s390/include/uapi/asm/kvm_para.h`
Header stub with only comments and include guard. No visible paravirtual ABI is defined here yet.

## `sources/bpf-next/arch/s390/include/uapi/asm/kvm_perf.h`
Perf/KVM integration metadata for s390, naming the entry/exit tracepoints and exit-reason field, and including `asm/sie.h` for decode tables. It is a userspace tooling header rather than a runtime implementation header.

## `sources/bpf-next/arch/s390/include/uapi/asm/monwriter.h`
Defines monitor-writer function codes and the packed record header used in writes to the monwriter device. This is a small record-format ABI.

## `sources/bpf-next/arch/s390/include/uapi/asm/perf_regs.h`
Enumerates the perf register numbers for s390 GPRs, FPRs, PSW mask, and PC. This is a tooling ABI for perf register snapshots.

## `sources/bpf-next/arch/s390/include/uapi/asm/pkey.h`
Extensive pkey userspace ABI covering older CCA key ioctls and newer generic key/APQN/keyblob/protected-key workflows, plus enums for key type/size and many packed or size-constrained buffers. It is a high-risk compatibility header because it mixes legacy fixed-size blob APIs with newer pointer-and-length APIs and makes hardware/APQN matching part of the contract.

## `sources/bpf-next/arch/s390/include/uapi/asm/posix_types.h`
s390 userspace kernel-type definitions such as `__kernel_size_t`, uid/gid/mode, and `__kernel_sigset_t`, then inclusion of generic posix types. This anchors the s390 userspace data model.

## `sources/bpf-next/arch/s390/include/uapi/asm/ptrace.h`
Major ptrace/user-register ABI header defining register offsets, PSW masks, `psw_t`, FP regs, PER structures, `user_pt_regs`, `user_regs_struct`, many s390-specific ptrace requests, and breakpoint/syscall opcodes. It is central to debugging, signal frames, and perf/BPF integration; fixed offsets and the old/new register-structure split are the main study points.

## `sources/bpf-next/arch/s390/include/uapi/asm/qeth.h`
Exports qeth private ioctl numbers and ARP/OAT query structures. The interface heavily uses packed structs with optional IPv4/IPv6 entry variants and user-provided buffers/lengths.

## `sources/bpf-next/arch/s390/include/uapi/asm/raw3270.h`
Constant definitions for raw 3270 commands, orders, attributes, colors, AIDs, and device numbering. This is a pure protocol/constants header for userspace 3270 tooling.

## `sources/bpf-next/arch/s390/include/uapi/asm/runtime_instr.h`
Defines the user-visible runtime-instrumentation control block layout, control bits, and inline load/store instruction wrappers. It is the binary contract consumed by the kernel wrapper in `asm/runtime_instr.h`; packed/aligned layout and raw instruction encoding are the critical aspects.

## `sources/bpf-next/arch/s390/include/uapi/asm/schid.h`
Defines the packed/aligned `struct subchannel_id` bitfield layout. This is reused widely by channel-I/O UAPIs and by the kernel helper header, so field packing is effectively ABI.

## `sources/bpf-next/arch/s390/include/uapi/asm/sclp_ctl.h`
Simple ioctl ABI for SCLP control, with `struct sclp_ctl_sccb` carrying a command word and SCCB address. It is a small userspace bridge into SCLP command execution.

## `sources/bpf-next/arch/s390/include/uapi/asm/setup.h`
Empty UAPI setup header with only SPDX line. No userspace-visible setup ABI is defined here in the provided view.

## `sources/bpf-next/arch/s390/include/uapi/asm/sie.h`
Pure decode/trace-support header exporting symbolic tables and macros for diagnose codes, SIGP orders, program interruption codes, intercept instruction decoding, and SIE intercept codes. Its role is tooling/observability rather than runtime control, and the macro-based decoder is intentionally parser-friendly.

## `sources/bpf-next/arch/s390/include/uapi/asm/sigcontext.h`
Defines the signal-context register save formats, vector extension save area, and `struct sigcontext`. It is a core userspace ABI for signal delivery/return, where register counts, frame size, and extension-area growth rules matter.

## `sources/bpf-next/arch/s390/include/uapi/asm/signal.h`
Exports signal numbers, `sigaction`, altstack type, and s390-specific signal constants like `SA_RESTORER`. The comments explicitly call out historical 31-bit/64-bit sigaction mismatch issues, making compatibility history part of the study note.

## `sources/bpf-next/arch/s390/include/uapi/asm/stat.h`
Defines the s390 `struct stat` layout with nanosecond timestamps. This is a legacy arch-specific stat ABI, so member sizes/order are the key point.

## `sources/bpf-next/arch/s390/include/uapi/asm/statfs.h`
Defines `struct statfs` and `struct statfs64` directly instead of using the generic header because of mixed integer sizes in 64-bit mode. The visible risk is exactly that ABI quirk: consumers cannot assume generic struct layout.

## `sources/bpf-next/arch/s390/include/uapi/asm/sthyi.h`
Single constant header defining `STHYI_FC_CP_IFL_CAP`. It is a tiny userspace-facing selector for the STHYI interface.

## `sources/bpf-next/arch/s390/include/uapi/asm/types.h`
Base s390 UAPI types, including `addr_t`, `saddr_t`, and packed/aligned `__vector128`. This feeds both user register/state ABIs and vector save areas elsewhere.

## `sources/bpf-next/arch/s390/include/uapi/asm/ucontext.h`
Defines `struct ucontext` and `struct ucontext_extended`, including flags for high GPRs and vector regs. This is the signal-frame userspace ABI paired with `sigcontext.h`, with extension growth explicitly anticipated.

## `sources/bpf-next/arch/s390/include/uapi/asm/unistd.h`
Userspace syscall-number entry header that includes generated `asm/unistd_64.h`. Its main relevance is that syscall numbers are build-generated, not hand-listed here.
