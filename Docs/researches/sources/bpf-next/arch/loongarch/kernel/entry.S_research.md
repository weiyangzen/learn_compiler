# Research: sources/bpf-next/arch/loongarch/kernel/entry.S

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

Exact per-file section was not found in the grouped report; the full grouped report is retained below.

## `sources/bpf-next/arch/loongarch/include/asm/loongarch.h`
- Purpose/keys: master LoongArch ISA/ABI header for CPUCFG, CSR/IOCSR numbers, bitfields, exception codes, interrupt IDs, page-size encodings, FPU control bits, and helper accessors like `read_cpucfg()`, `csr_read*()`, `rdtime_*()`, `read_csr_excode()`.
- Deps/role: depends on kernel bit macros, LoongArch intrinsics, and config width; it is the architectural contract used by trap code, MMU/TLB management, timekeeping, perf, KVM, modules, and low-level asm.
- Risks/notes: correctness is highly bitfield-sensitive; there are visible typo-style names (`MATC_SHITF`, `hypervirsor`) and several macros encode ABI assumptions that must stay synchronized with hardware manuals and asm users.

## `sources/bpf-next/arch/loongarch/include/asm/loongson.h`
- Purpose/keys: Loongson platform register map header covering SoC/LS7A MMIO regions, GPIO, interrupt/LPC/ACPI/RTC registers, DMA node bits, and relaxed write helpers `xconf_writel()`/`xconf_writeq()` that force completion with a following byte load.
- Deps/role: uses uncached address translation helpers and generic I/O APIs; it anchors board/chipset code such as ACPI, interrupt routing, wakeup, PCI host, and firmware interactions.
- Risks/notes: raw volatile MMIO macros bypass type safety and ordering subtleties matter; addresses are platform-specific and unsuitable outside matching Loongson chipsets.

## `sources/bpf-next/arch/loongarch/include/asm/mmu.h`
- Purpose/keys: defines `mm_context_t` as per-mm ASID state (`asid[NR_CPUS]`) plus a `vdso` pointer.
- Deps/role: consumed by `mm_struct` and MMU context switching code to track per-CPU address-space tags and VDSO placement.
- Risks/notes: minimal structure means most policy lives elsewhere; ASID array scaling is tied directly to `NR_CPUS`.

## `sources/bpf-next/arch/loongarch/include/asm/mmu_context.h`
- Purpose/keys: implements ASID versioning/allocation and switch/drop paths with helpers like `asid_valid()`, `get_new_mmu_context()`, `atomic_update_pgd_asid()`, `switch_mm_irqs_off()`, and `drop_mmu_context()`.
- Deps/role: depends on `cpu_data`, CSR accessors, `init_mm`, `invalid_pg_dir`, TLB flush helpers, IRQ save/restore, and mm cpumasks; it is the core MMU context-switch path for scheduling and TLB lifetime management.
- Risks/notes: ASID rollover handling is critical; ordering around CSR writes and flushes must remain exact or stale translations persist. `atomic_update_pgd_asid()` only writes `PGDL`, so study surrounding paging setup to confirm high-half handling elsewhere.

## `sources/bpf-next/arch/loongarch/include/asm/module.h`
- Purpose/keys: module-loader arch metadata for GOT/PLT/PLT-index sections, ORC unwind payload, and ftrace trampolines; includes emitters like `emit_got_entry()` and `emit_plt_entry()` plus lookup helpers.
- Deps/role: relies on ELF section headers and LoongArch instruction encoders from `asm/inst.h`; used by module relocation code to synthesize indirect call stubs and unwind metadata.
- Risks/notes: PLT emission is width-dependent and relocation-immediate packing must match ISA encoding exactly; duplicate lookup is linear and assumes section bookkeeping is consistent.

## `sources/bpf-next/arch/loongarch/include/asm/module.lds.h`
- Purpose/keys: linker-script fragment reserving `.got`, `.plt`, `.plt.idx`, and `.ftrace_trampoline` output sections with byte placeholders.
- Deps/role: consumed by module linking to ensure arch-private sections exist even when initially empty.
- Risks/notes: tiny but ABI-relevant; section names must stay aligned with module loader expectations.

## `sources/bpf-next/arch/loongarch/include/asm/numa.h`
- Purpose/keys: NUMA address/node helpers `pa_to_nid()` and `nid_to_addrbase()`, plus NUMA CPU mapping declarations and no-op fallbacks when `CONFIG_NUMA` is off.
- Deps/role: integrates firmware-discovered topology with CPU/node registration and memory placement.
- Risks/notes: `pa_to_nid()` hardcodes top-address nibble extraction with `NODE_ADDRSPACE_SHIFT 44`; that encoding is platform-policy, not generic LoongArch behavior.

## `sources/bpf-next/arch/loongarch/include/asm/orc_header.h`
- Purpose/keys: emits a `.orc_header` section containing a 20-byte `ORC_HASH`.
- Deps/role: depends on generated `asm/orc_hash.h`; used by ORC tooling/runtime to validate unwind entry layout compatibility.
- Risks/notes: hash mismatch breaks ORC consumer/producer compatibility; this is build-pipeline glue, not runtime logic.

## `sources/bpf-next/arch/loongarch/include/asm/orc_lookup.h`
- Purpose/keys: defines ORC lookup-table geometry with `LOOKUP_BLOCK_ORDER/SIZE` and externs `orc_lookup[]`, `orc_lookup_end[]`, `_stext`, `_etext`.
- Deps/role: shared by ORC unwinder and linker script to accelerate IP-to-ORC-range lookup.
- Risks/notes: block-size tuning trades binary size for unwind speed; kernel text start/stop assumptions matter for correctness.

## `sources/bpf-next/arch/loongarch/include/asm/orc_types.h`
- Purpose/keys: declares ORC register/type enums and the packed `struct orc_entry` describing stack unwinding state (`sp_offset`, `fp_offset`, `ra_offset`, base regs, type, signal).
- Deps/role: consumed by objtool/ORC generation and runtime unwinder.
- Risks/notes: field packing is ABI-sensitive; even small layout changes require coordinated toolchain/runtime updates.

## `sources/bpf-next/arch/loongarch/include/asm/page.h`
- Purpose/keys: core page abstractions: hugepage geometry, `pte_t/pgd_t/pgprot_t`, physical/virtual conversions, `virt_to_page()`/`page_to_virt()`, and KFENCE-aware variants.
- Deps/role: sits at the center of memory management, depending on address-space constants, PFN helpers, and memory model headers.
- Risks/notes: `__pa/__va` are explicitly limited to mem-init contexts; dual DMW/TLB page translation paths under KFENCE show that kernel virtual address interpretation is nontrivial on LoongArch.

## `sources/bpf-next/arch/loongarch/include/asm/paravirt.h`
- Purpose/keys: declares paravirt init hooks `pv_ipi_init()`, `pv_time_init()`, `pv_spinlock_init()` with zero-return stubs when disabled.
- Deps/role: provides an architecture-local entry surface for KVM/paravirt support without forcing callers to sprinkle config guards.
- Risks/notes: behavior is entirely external when enabled; this header only defines the call contract.

## `sources/bpf-next/arch/loongarch/include/asm/pci.h`
- Purpose/keys: PCI arch policy constants (`PCIBIOS_MIN_IO/MEM`), `HAVE_PCI_MMAP`, `pcibios_assign_all_busses()`, and `mcfg_addr_init()`.
- Deps/role: bridges generic PCI code with LoongArch MMIO and ECAM setup.
- Risks/notes: intentionally thin; actual topology/resource policy is elsewhere.

## `sources/bpf-next/arch/loongarch/include/asm/percpu.h`
- Purpose/keys: per-CPU access layer using `$r21`/`PERCPU_BASE_KS`, with `set_my_cpu_offset()`, AMO-based add/and/or ops, direct `ldx/stx` reads/writes on 64-bit, and protected `xchg/cmpxchg`.
- Deps/role: depends on CSR access, cmpxchg, preemption control, and optional explicit reloc models for modules; this is the fast path for percpu variable access.
- Risks/notes: register convention is architectural ABI; AMO helpers assume size 4 or 8 only, and correctness depends on preemption disable plus hardware AMO availability.

## `sources/bpf-next/arch/loongarch/include/asm/perf_event.h`
- Purpose/keys: perf/BPF register bridge macros `perf_arch_bpf_user_pt_regs()` and `perf_arch_fetch_caller_regs()`, storing IP in `csr_era` and frame address in `regs[3]`.
- Deps/role: used by perf and BPF stack sampling logic.
- Risks/notes: caller-reg capture is intentionally minimal and assumes standard frame usage.

## `sources/bpf-next/arch/loongarch/include/asm/pgalloc.h`
- Purpose/keys: page-table allocation/population helpers for pmd/pud/p4d/pte, TLB-free hooks, and `pagetable_init()`/`populate_kernel_pte()` declarations.
- Deps/role: plugs LoongArch page-table object construction into generic MM allocation flows, including `ptdesc` constructors and initial invalid-table setup.
- Risks/notes: constructor symmetry matters for memory-accounting and debug features; kernel/user population paths differ by whether they receive raw `pte_t *` or `pgtable_t`.

## `sources/bpf-next/arch/loongarch/include/asm/pgtable-bits.h`
- Purpose/keys: defines software and hardware PTE/PMD bit layout for 32/64-bit, cache modes, `_PFN_MASK`, standard page protections, and `pgprot_nx/noncached/writecombine()`.
- Deps/role: consumed by all page-table construction and permission transitions; uses privilege levels from `loongarch.h`.
- Risks/notes: bit reuse differs sharply between 32-bit and 64-bit; some software bits alias hardware bits, so invalid-present/protnone/dirty semantics must remain coordinated with fault handlers.

## `sources/bpf-next/arch/loongarch/include/asm/pgtable.h`
- Purpose/keys: full page-table API and geometry, invalid-table sentinel scheme, swap entry encoding, PTE/PMD mutation helpers, THP support, vmalloc/vmemmap ranges, and TLB update hooks.
- Deps/role: central integration layer between generic Linux MM and LoongArch paging/TLB hardware, relying on `page.h`, `pgtable-bits.h`, fixmap/sparsemem, and arch TLB updater `__update_tlb()`.
- Risks/notes: many invariants depend on invalid table addresses rather than explicit valid bits; THP/global-bit handling and swap encoding are ABI-critical. Virtual layout formulas depend on `cpu_vabits`, KASAN, KFENCE, and page-table level config.

## `sources/bpf-next/arch/loongarch/include/asm/prefetch.h`
- Purpose/keys: asm-only `pref_load`/`pref_store` macros wrapping `preld` when `CONFIG_CPU_HAS_PREFETCH` is enabled.
- Deps/role: used by hand-written asm hot paths.
- Risks/notes: no C API here; prefetch availability is compile-time gated, so asm callers must tolerate it compiling to nothing.

## `sources/bpf-next/arch/loongarch/include/asm/processor.h`
- Purpose/keys: task size constants, FP register representations, `thread_struct`, initial thread state, stack-top policy, `start_thread()`, saved-register helpers, and prefetch builtin exposure.
- Deps/role: defines per-thread architectural state for scheduler, signal, ptrace, FPU/LBT save-restore, breakpoints, and VDSO metadata.
- Risks/notes: `thread_struct` layout is assembly-coupled via generated offsets; conditional copying of FPU/LBT state at fork makes ordering and alignment deliberate.

## `sources/bpf-next/arch/loongarch/include/asm/ptrace.h`
- Purpose/keys: kernel `struct pt_regs`, register access helpers, user/kernel mode tests, stack inspection helpers, kernel argument extraction, and `current_pt_regs()`.
- Deps/role: shared by traps, syscall entry, kprobes/ftrace/perf, signal handling, and debugging.
- Risks/notes: comments explicitly require synchronization with `regoffset_table[]`; stack walking helpers assume standard pt_regs placement at stack top.

## `sources/bpf-next/arch/loongarch/include/asm/qspinlock.h`
- Purpose/keys: paravirt qspinlock extensions using static keys, per-CPU steal-time data, unfair TAS fallback in `virt_spin_lock()`, and `vcpu_is_preempted(cpu)` macro.
- Deps/role: layers KVM-aware heuristics onto generic qspinlock.
- Risks/notes: fallback intentionally sacrifices fairness to avoid preempted-holder pathologies; macro form avoids unintended NUMA cacheline traffic.

## `sources/bpf-next/arch/loongarch/include/asm/regdef.h`
- Purpose/keys: assembler register aliases (`zero`, `ra`, `sp`, `a0`…`s8`) matching LoongArch calling convention.
- Deps/role: used throughout handwritten asm.
- Risks/notes: pure ABI mapping; any mismatch would corrupt all asm code.

## `sources/bpf-next/arch/loongarch/include/asm/seccomp.h`
- Purpose/keys: seccomp audit architecture identifiers and names for 32/64-bit LoongArch, with `SECCOMP_ARCH_NATIVE_NR = NR_syscalls`.
- Deps/role: connects syscall filtering/auditing to LoongArch syscall ABI.
- Risks/notes: syscall count and arch ID must stay aligned with uapi syscall tables.

## `sources/bpf-next/arch/loongarch/include/asm/serial.h`
- Purpose/keys: serial defaults `BASE_BAUD 0` and `STD_COM_FLAGS`.
- Deps/role: feeds generic serial setup.
- Risks/notes: intentionally sparse; real UART clocks/platform wiring are elsewhere.

## `sources/bpf-next/arch/loongarch/include/asm/set_memory.h`
- Purpose/keys: declarations for runtime page-attribute changes (`set_memory_x/nx/ro/rw`) and direct-map validity helpers.
- Deps/role: used by module text, strict RWX, and direct-map maintenance.
- Risks/notes: interface surface only; implementation determines TLB/cache synchronization correctness.

## `sources/bpf-next/arch/loongarch/include/asm/setup.h`
- Purpose/keys: boot/exception setup declarations, vector storage, `set_handler()` APIs, relocatable-kernel relocation metadata, and `kaslr_offset()`.
- Deps/role: connects early boot, exception vector initialization, and relocatable/KASLR support.
- Risks/notes: exported symbols like `exception_handlers` and relocation boundaries are linker-coupled; bad offsets break boot very early.

## `sources/bpf-next/arch/loongarch/include/asm/sigframe.h`
- Purpose/keys: defines `struct rt_sigframe` as `siginfo + ucontext`.
- Deps/role: kernel signal delivery/restoration ABI.
- Risks/notes: user-visible frame layout must remain stable.

## `sources/bpf-next/arch/loongarch/include/asm/smp.h`
- Purpose/keys: SMP operations table, CPU topology maps, CPU-number/logical-ID mappings, IPI action IDs, secondary boot data, and wrappers for call-function IPIs and hotplug hooks.
- Deps/role: core SMP control plane for bring-up, IPI routing, topology exposure, and hotplug.
- Risks/notes: `raw_smp_processor_id()` is VDSO-protected; mapping arrays start invalid and are later firmware-populated, so early ordering matters.

## `sources/bpf-next/arch/loongarch/include/asm/sparsemem.h`
- Purpose/keys: sparsemem section sizing, `MAX_PHYSMEM_BITS`, optional `VMEMMAP_SIZE`, and reserved memblock region count.
- Deps/role: feeds memory model sizing and vmemmap placement calculations.
- Risks/notes: `SECTION_SIZE_BITS 29` is tied to largest hugepage size assumption.

## `sources/bpf-next/arch/loongarch/include/asm/spinlock.h`
- Purpose/keys: arch umbrella header selecting processor/qspinlock/qrwlock pieces.
- Deps/role: includes generic lock implementations with LoongArch-specific hooks.
- Risks/notes: no local logic; behavior lives in included headers.

## `sources/bpf-next/arch/loongarch/include/asm/spinlock_types.h`
- Purpose/keys: exports generic qspinlock/qrwlock type definitions.
- Deps/role: type-level companion to `spinlock.h`.
- Risks/notes: intentionally empty of local policy.

## `sources/bpf-next/arch/loongarch/include/asm/stackframe.h`
- Purpose/keys: major asm macro library for exception/syscall frame save-restore, DMW setup, mode setup, stack switching, unwind CFI hints, and `STACKLEAK_ERASE`.
- Deps/role: consumed by entry/trap asm and tied to generated offsets, CSR definitions, thread-info layout, and ORC/CFI metadata.
- Risks/notes: this is one of the most ABI-critical files; save/restore order, user-vs-kernel stack switching, and `u0/tp` handling must match `pt_regs` layout exactly.

## `sources/bpf-next/arch/loongarch/include/asm/stackprotector.h`
- Purpose/keys: declares `__stack_chk_guard` and provides `boot_init_stack_canary()` to seed current task and global canary.
- Deps/role: boot-time integration point for GCC stack protector.
- Risks/notes: comment correctly notes it must be called from never-returning code and always inlined.

## `sources/bpf-next/arch/loongarch/include/asm/stacktrace.h`
- Purpose/keys: stack classification structs, `get_stack_info()` API, `on_thread_stack()`, and `prepare_frametrace()` inline asm that snapshots GPRs/CSRs into `pt_regs`.
- Deps/role: used by unwinder, stack dumping, and tracing/debug infrastructure.
- Risks/notes: `prepare_frametrace()` is register/offset sensitive and uses `pcaddi` tricks; any pt_regs layout drift would silently corrupt trace capture.

## `sources/bpf-next/arch/loongarch/include/asm/string.h`
- Purpose/keys: declares arch `memset/memcpy/memmove` for 64-bit and redirects to unsanitized `__mem*` versions for non-instrumented KASAN files.
- Deps/role: performance and sanitizer integration surface for core memory routines.
- Risks/notes: KASAN redirection plus `__NO_FORTIFY` avoids recursion/instrumentation mismatches; only 64-bit provides arch routines here.

## `sources/bpf-next/arch/loongarch/include/asm/suspend.h`
- Purpose/keys: declarations for common suspend/resume/wakeup entry points.
- Deps/role: architecture suspend implementation boundary.
- Risks/notes: interface only.

## `sources/bpf-next/arch/loongarch/include/asm/switch_to.h`
- Purpose/keys: declares low-level `__switch_to()` and wraps it with `switch_to()` that first drops FPU/LBT ownership and switches hardware breakpoints.
- Deps/role: scheduler context-switch glue between C scheduler and asm switch routine.
- Risks/notes: new-thread behavior is documented: code after `__switch_to()` is skipped for freshly forked threads, so ordering before the call is critical.

## `sources/bpf-next/arch/loongarch/include/asm/syscall.h`
- Purpose/keys: LoongArch syscall ABI helpers: number in `regs[11]`, return/error in `regs[4]`, rollback via `orig_a0`, argument extraction for six-arg syscalls, and audit arch ID.
- Deps/role: used by ptrace/seccomp/audit/syscall tracing layers and VDSO fallback logic.
- Risks/notes: argument handling relies on the LoongArch calling convention split between `orig_a0` and `regs[5..9]`; wrong register mapping would break tracing and seccomp.

## `sources/bpf-next/arch/loongarch/include/asm/thread_info.h`
- Purpose/keys: defines low-level `thread_info`, thread stack geometry (`THREAD_SIZE 16K`), current-thread pointer registers (`$tp`, `$sp`), and LoongArch-specific TIF bits for FPU/SIMD/LBT/32-bit modes/singlestep.
- Deps/role: directly consumed by entry asm and scheduler/preemption logic.
- Risks/notes: comments stress cacheline fit and shared-stack placement; field order is assembly-coupled.

## `sources/bpf-next/arch/loongarch/include/asm/time.h`
- Purpose/keys: clock-frequency globals, `calc_const_freq()` from CPUCFG4/5, clockevent/source init declarations, and `clockevent_set_clock()`.
- Deps/role: ties CPUCFG-derived timer frequency to generic clockevents/clocksource registration.
- Risks/notes: frequency computation silently returns 0 if LLFTP/base multiplier/divider are absent, so callers must handle missing constant-rate counters.

## `sources/bpf-next/arch/loongarch/include/asm/timex.h`
- Purpose/keys: cycle counter helpers `get_cycles()`, `get_cycles_hi()`, and `get_cycles64()` based on `rdtime_*`.
- Deps/role: used by scheduler timing, profiling, VDSO, and clocksource code.
- Risks/notes: 32-bit `get_cycles64()` uses a retry loop to avoid torn reads; any change must preserve monotonicity.

## `sources/bpf-next/arch/loongarch/include/asm/tlb.h`
- Purpose/keys: low-level TLB op wrappers (`tlbclr`, `tlbflush`, probe/read/write/fill), invalidation opcode enum, specialized `invtlb*()` forms, and `tlb_flush()` integration with `mmu_gather`.
- Deps/role: bridges generic Linux TLB invalidation machinery with LoongArch instructions and fault handlers.
- Risks/notes: inline helpers use `BUILD_BUG_ON` to force constant-zero operands for specialized forms; opcodes are semantic contract with hardware and virtualization.

## `sources/bpf-next/arch/loongarch/include/asm/tlbflush.h`
- Purpose/keys: declares local and SMP-aware TLB flush APIs, with UP macros aliasing directly to local versions.
- Deps/role: public interface consumed by MMU, fault, and context-switch code.
- Risks/notes: split between local and global variants makes SMP correctness depend on implementations outside this header.

## `sources/bpf-next/arch/loongarch/include/asm/topology.h`
- Purpose/keys: NUMA and SMP topology helpers including `cpumask_of_node()`, `pcibus_to_node()`, `node_distance()`, LLC/core/sibling masks, and package/core IDs from `cpu_data`.
- Deps/role: used by scheduler, cacheinfo, PCI locality, and generic topology export.
- Risks/notes: `cpumask_of_pcibus()` is a placeholder returning `cpu_online_mask`, so PCI locality is not refined here.

## `sources/bpf-next/arch/loongarch/include/asm/types.h`
- Purpose/keys: pulls in generic integer types and defines `_ULCAST_`/`_U64CAST_` helpers differently for C vs assembler.
- Deps/role: ubiquitous casting utility for register-bit macros.
- Risks/notes: tiny but foundational; many bit definitions depend on these cast wrappers.

## `sources/bpf-next/arch/loongarch/include/asm/uaccess.h`
- Purpose/keys: full user access layer implementing `get_user/put_user`, raw inline asm load/store sequences, exception-table fixups, `__copy_user`, `clear_user`, string helpers, and nofault kernel access wrappers.
- Deps/role: central to syscall argument copying, ptrace, signal, and general user/kernel boundary handling; depends on extable support, `access_ok()`, and LoongArch load/store instructions.
- Risks/notes: fault-fixup paths are architecture-critical; 32-bit 64-bit-value access splits into two word accesses and must keep zero-on-fault semantics. `__get_kernel_nofault/__put_kernel_nofault` also log exception code and caller on failure, which is useful for study/debug.

## `sources/bpf-next/arch/loongarch/include/asm/unistd.h`
- Purpose/keys: includes uapi syscall numbers and sets arch wants flags like `__ARCH_WANT_SYS_CLONE` and `__ARCH_WANT_MEMFD_SECRET`.
- Deps/role: kernel-side syscall feature selection surface.
- Risks/notes: syscall count is just `__NR_syscalls`; real numbering is delegated to generated uapi headers.

## `sources/bpf-next/arch/loongarch/include/asm/unwind.h`
- Purpose/keys: unwind-state structure, unwinder type enum, start/next/get-return APIs, graph-tracing integration, and `__unwind_start()` bootstrap logic for current/remote task or pt_regs contexts.
- Deps/role: shared by guess/prologue/ORC unwinders and stacktrace consumers.
- Risks/notes: remote-task initialization uses saved scheduler RA/CFA, not live pt_regs; correctness depends on stack classification and ftrace graph return-address rewriting.

## `sources/bpf-next/arch/loongarch/include/asm/unwind_hints.h`
- Purpose/keys: exposes assembler and C unwind-hint macros mapping LoongArch frames to objtool/ORC metadata.
- Deps/role: used heavily in entry/stackframe asm and low-level C helpers that save/restore frames.
- Risks/notes: metadata-only file, but bad hints degrade unwinding/debuggability without obvious functional failure.

## `sources/bpf-next/arch/loongarch/include/asm/uprobes.h`
- Purpose/keys: LoongArch uprobes ABI: opcode type, breakpoint instructions, XOL sizing, `arch_uprobe` storage, per-task saved trap state, and optional handlers.
- Deps/role: bridges generic uprobes to LoongArch break encodings and instruction emulation.
- Risks/notes: `MAX_UINSN_BYTES 8` shows two-instruction probe handling; simulation vs XOL correctness depends on decoder elsewhere.

## `sources/bpf-next/arch/loongarch/include/asm/vdso.h`
- Purpose/keys: defines `struct loongarch_vdso_info` with VDSO image pointer/size, sigreturn offset, and code mapping, plus global `vdso_info`.
- Deps/role: kernel-side metadata for mapping and locating the LoongArch VDSO.
- Risks/notes: comment says code/data mappings but struct only exposes one mapping field here; actual data mapping likely handled elsewhere.

## `sources/bpf-next/arch/loongarch/include/asm/vdso/arch_data.h`
- Purpose/keys: VDSO-shared arch data structures, notably per-CPU `node` data in `vdso_pcpu_data` and arrayed `vdso_arch_data`.
- Deps/role: exported into VDSO data page for userspace fast paths needing lightweight topology.
- Risks/notes: size scales with `NR_CPUS`, so ABI and memory footprint both matter.

## `sources/bpf-next/arch/loongarch/include/asm/vdso/clocksource.h`
- Purpose/keys: declares `VDSO_ARCH_CLOCKMODES` as `VDSO_CLOCKMODE_CPU`.
- Deps/role: tells generic VDSO time code that LoongArch uses direct CPU counter mode.
- Risks/notes: narrow but performance-critical policy knob.

## `sources/bpf-next/arch/loongarch/include/asm/vdso/getrandom.h`
- Purpose/keys: inline VDSO fallback wrapper `getrandom_syscall()` issuing `syscall 0` with LoongArch argument registers.
- Deps/role: used by VDSO getrandom implementation when it must drop to the kernel.
- Risks/notes: clobber list explicitly names temp registers; syscall register contract must match kernel ABI exactly.

## `sources/bpf-next/arch/loongarch/include/asm/vdso/gettimeofday.h`
- Purpose/keys: generic-gettimeofday VDSO support: syscall fallbacks for `gettimeofday`, `clock_gettime`, `clock_getres`, and direct hardware counter read `__arch_get_hw_counter()` via `rdtime.d`.
- Deps/role: plugs LoongArch into generic VDSO time code.
- Risks/notes: fallback path is syscall-only; fast counter read assumes 64-bit `rdtime.d` availability even in generic path.

## `sources/bpf-next/arch/loongarch/include/asm/vdso/processor.h`
- Purpose/keys: VDSO-local `cpu_relax()` as `barrier()`.
- Deps/role: lightweight userspace-side spin-wait primitive.
- Risks/notes: no pause/yield instruction, just compiler barrier.

## `sources/bpf-next/arch/loongarch/include/asm/vdso/vdso.h`
- Purpose/keys: VDSO common header exposing `VVAR_SIZE`.
- Deps/role: shared by VDSO code and build system.
- Risks/notes: size depends on generic `VDSO_NR_PAGES` and `PAGE_SHIFT`, so ABI changes if either changes.

## `sources/bpf-next/arch/loongarch/include/asm/vdso/vsyscall.h`
- Purpose/keys: thin wrapper pulling in generic VDSO vsyscall helpers after including datapage definitions.
- Deps/role: arch glue only.
- Risks/notes: ordering comment matters for macro visibility.

## `sources/bpf-next/arch/loongarch/include/asm/vermagic.h`
- Purpose/keys: module vermagic arch string composition from family `"LOONGARCH "` and kernel width.
- Deps/role: affects module load compatibility checks.
- Risks/notes: build-time string ABI; width mismatch prevents module insertion.

## `sources/bpf-next/arch/loongarch/include/asm/video.h`
- Purpose/keys: framebuffer I/O helpers implemented via `memcpy/memset` on forced `__iomem` casts.
- Deps/role: integrates with generic fb/video code.
- Risks/notes: assumes simple MMIO framebuffer semantics; no explicit barriers or special burst handling.

## `sources/bpf-next/arch/loongarch/include/asm/vmalloc.h`
- Purpose/keys: empty placeholder header with include guard.
- Deps/role: satisfies generic include expectations.
- Risks/notes: no arch-specific vmalloc overrides here.

## `sources/bpf-next/arch/loongarch/include/uapi/asm/Kbuild`
- Purpose/keys: exports generated syscall headers `unistd_32.h` and `unistd_64.h` into uapi build.
- Deps/role: packaging/build metadata for userspace-visible syscall numbers.
- Risks/notes: small but required for header installation completeness.

## `sources/bpf-next/arch/loongarch/include/uapi/asm/auxvec.h`
- Purpose/keys: defines `AT_SYSINFO_EHDR` and `AT_VECTOR_SIZE_ARCH`.
- Deps/role: userspace ABI for ELF auxiliary vectors, especially VDSO discovery.
- Risks/notes: stable userspace contract.

## `sources/bpf-next/arch/loongarch/include/uapi/asm/bpf_perf_event.h`
- Purpose/keys: aliases `bpf_user_pt_regs_t` to `struct user_pt_regs`.
- Deps/role: BPF userspace/kernel ABI bridge for perf register contexts.
- Risks/notes: directly inherits ptrace register ABI.

## `sources/bpf-next/arch/loongarch/include/uapi/asm/break.h`
- Purpose/keys: enumerates software break codes used by BUG, kprobes, uprobes, debugger breakpoints, and arithmetic traps.
- Deps/role: shared instruction-encoding ABI across kernel, debuggers, and probe machinery.
- Risks/notes: code values must remain stable for tooling and trap handlers.

## `sources/bpf-next/arch/loongarch/include/uapi/asm/byteorder.h`
- Purpose/keys: declares LoongArch userspace byte order as little-endian via generic header.
- Deps/role: userspace ABI baseline.
- Risks/notes: none beyond ABI stability.

## `sources/bpf-next/arch/loongarch/include/uapi/asm/hwcap.h`
- Purpose/keys: userspace HWCAP bit assignments for CPUCFG, LAM, UAL, FPU, LSX/LASX, CRC32, crypto, virtualization, LBT, PTW, LSPW, SCQ, and LAM_BH.
- Deps/role: exposed through ELF auxv/capability reporting; set by CPU probe code.
- Risks/notes: must track `elf_hwcap` population exactly.

## `sources/bpf-next/arch/loongarch/include/uapi/asm/kvm.h`
- Purpose/keys: KVM userspace ABI for LoongArch: register structs, `KVM_SET/GET_ONE_REG` namespaces, VCPU/VM feature controls, IOCSR entries, irqchip sizing, and device group IDs.
- Deps/role: contract between KVM kernel implementation and VMMs such as QEMU.
- Risks/notes: extensive ABI surface; bit layouts and register-set encoding are frozen once exposed. Good study target for virtualization support boundaries.

## `sources/bpf-next/arch/loongarch/include/uapi/asm/kvm_para.h`
- Purpose/keys: paravirt CPUCFG emulation region and KVM feature bits (`IPI`, `STEAL_TIME`, `PREEMPT`, userspace-configurable extioi/hcall bits).
- Deps/role: guest-visible paravirtualization ABI via `cpucfg`.
- Risks/notes: range `0x40000000..0x400000ff` is reserved semantic space; guest/kernel/hypervisor must agree exactly.

## `sources/bpf-next/arch/loongarch/include/uapi/asm/perf_regs.h`
- Purpose/keys: enumerates perf register IDs from PC through R31.
- Deps/role: userspace perf register sampling ABI.
- Risks/notes: numbering stability matters for tools.

## `sources/bpf-next/arch/loongarch/include/uapi/asm/ptrace.h`
- Purpose/keys: userspace ptrace register offsets, `user_pt_regs`, FP/LSX/LASX/LBT/watch state structs, and `PTRACE_SYSEMU` request codes.
- Deps/role: debugger/core-dump/signal ABI surface.
- Risks/notes: watch-state v1/v2 dual layouts indicate ABI evolution; register layout must match kernel save format where exposed.

## `sources/bpf-next/arch/loongarch/include/uapi/asm/reg.h`
- Purpose/keys: numeric indices for saved GPRs and CSR fields in exception/register dumps plus `LOONGARCH_EF_SIZE`.
- Deps/role: used by debuggers, ptrace tooling, and possibly crash analyzers.
- Risks/notes: user-visible numbering ABI.

## `sources/bpf-next/arch/loongarch/include/uapi/asm/setup.h`
- Purpose/keys: exports `COMMAND_LINE_SIZE 4096`.
- Deps/role: shared boot ABI constant.
- Risks/notes: changing it affects bootloader/kernel/userspace expectations.

## `sources/bpf-next/arch/loongarch/include/uapi/asm/sigcontext.h`
- Purpose/keys: signal context ABI, extension record header `sctx_info`, flags, and extension payloads for FPU/LSX/LASX/LBT with alignment/magic constants.
- Deps/role: kernel signal delivery/restoration and libc/userspace signal trampolines.
- Risks/notes: extensible tail design is deliberate; magic/alignment values are ABI-defining.

## `sources/bpf-next/arch/loongarch/include/uapi/asm/signal.h`
- Purpose/keys: signal stack size defaults `MINSIGSTKSZ` and `SIGSTKSZ`, then generic signal API include.
- Deps/role: userspace signal ABI.
- Risks/notes: fixed stack-size constants affect altstack users.

## `sources/bpf-next/arch/loongarch/include/uapi/asm/ucontext.h`
- Purpose/keys: defines `struct ucontext` with explicit large padding before `uc_mcontext` to preserve future extensibility.
- Deps/role: userspace-visible signal frame ABI.
- Risks/notes: comments explain the layout rationale; this should be treated as frozen ABI.

## `sources/bpf-next/arch/loongarch/include/uapi/asm/unistd.h`
- Purpose/keys: selects 32-bit or 64-bit generated syscall table based on `__BITS_PER_LONG`.
- Deps/role: top-level userspace syscall-number include.
- Risks/notes: simple dispatch header, but central to ABI.

## `sources/bpf-next/arch/loongarch/kernel/Makefile`
- Purpose/keys: lists core kernel objects, config-conditional objects, unwinder variants, tracing/perf/probes pieces, and per-file sanitizer/ftrace warning flags.
- Deps/role: build integration map for the LoongArch kernel subtree; also emits `vmlinux.lds`.
- Risks/notes: object ordering matters for init and arch linkage; several files explicitly remove ftrace/KASAN instrumentation, signalling sensitive low-level code.

## `sources/bpf-next/arch/loongarch/kernel/access-helper.h`
- Purpose/keys: tiny helpers `__get_inst()` and `__get_addr()` choosing between `get_user()` and `get_kernel_nofault()`.
- Deps/role: shared utility for instruction/address fetch in code that may inspect user or kernel memory.
- Risks/notes: keeps fault behavior explicit through the `user` boolean.

## `sources/bpf-next/arch/loongarch/kernel/acpi.c`
- Purpose/keys: LoongArch ACPI bootstrap and NUMA/CPU-hotplug glue: table mapping/ioremap policy, MADT parsing, processor/EIO PIC discovery, PPTT topology parsing, SRAT CPU affinity handling, hotplug `acpi_map_cpu()/acpi_unmap_cpu()`, and CPU UID lookup.
- Deps/role: integrates ACPI with CPU logical mapping arrays, NUMA node setup, early console fallback, interrupt topology, suspend hook selection, and Loongson platform state.
- Risks/notes: CPU logical/physical mapping is built in multiple passes and tied to boot CPU ID; errors here affect SMP bring-up, NUMA locality, and hotplug. `acpi_os_ioremap()` chooses cacheable vs uncacheable mapping based on `memblock_is_memory()`.

## `sources/bpf-next/arch/loongarch/kernel/alternative.c`
- Purpose/keys: runtime/boot-time alternative instruction patching with debug boot param, branch-offset recomputation, NOP padding, and `text_poke_early()` that patches under local IRQ disable then flushes caches.
- Deps/role: uses `struct alt_instr`, LoongArch instruction decoder fields, feature bits, icache/wb flush helpers, and linker-provided alternative sections.
- Risks/notes: explicitly rejects PC-relative instructions in replacements and only handles branch relocation classes it understands; patch ordering is intentional because later alternatives may overwrite earlier ones.

## `sources/bpf-next/arch/loongarch/kernel/asm-offsets.c`
- Purpose/keys: emits assembly-visible offsets and constants for `pt_regs`, `task_struct`, `thread_info`, `thread_struct`, FPU/LBT state, MM structures, signal frames, SMP boot data, KVM arch state, and VDSO page counts.
- Deps/role: generated output synchronizes C layout with handwritten asm.
- Risks/notes: this file is the coupling point for many headers; any structural change without regenerated offsets breaks entry/switch/KVM asm immediately.

## `sources/bpf-next/arch/loongarch/kernel/cacheinfo.c`
- Purpose/keys: populates generic `cpu_cacheinfo` from `current_cpu_data.cache_leaves`, computes cache levels/leaves, and fills shared CPU masks based on SMT sibling and shared-cache flags.
- Deps/role: bridges CPU probe cache descriptors and Linux cacheinfo/topology subsystems.
- Risks/notes: shared-cache inference assumes identical leaf ordering across CPUs and same-node restriction; comments show shared/private determination is flag-byte based.

## `sources/bpf-next/arch/loongarch/kernel/cpu-probe.c`
- Purpose/keys: CPU feature discovery and reporting, HWCAP population, SIMD width boot override/finalization, address-bit probing, vendor/core naming via IOCSR, ASID/timer/TLB sizing, and `elf_hwcap`/`__ua_limit`/`vm_map_base` setup.
- Deps/role: central architecture capability initialization feeding MMU, ELF auxv, VDSO, uaccess, perf, FPU, LBT, and topology code.
- Risks/notes: mixes CPUCFG, CSR, and IOCSR data sources; feature gating affects userspace-visible HWCAPs. `simd` boot param can mask LSX/LASX even when hardware has them, so study boot policy interactions if vector behavior is surprising.

## `sources/bpf-next/arch/loongarch/kernel/crash_dump.c`
- Purpose/keys: implements `copy_oldmem_page()` by `memremap()`ing a PFN, copying via `copy_to_iter()`, then `memunmap()`ing.
- Deps/role: kdump/crash-dump reader for old kernel memory.
- Risks/notes: simple page-at-a-time path; partial copy returns copied byte count, not a hard error, which callers must interpret correctly.

## `sources/bpf-next/arch/loongarch/kernel/dma.c`
- Purpose/keys: `acpi_arch_dma_setup()` reads ACPI DMA ranges, derives maximum reachable DMA address, and clamps device DMA masks/limits accordingly.
- Deps/role: hooks LoongArch devices into generic ACPI DMA-direct policy.
- Risks/notes: only updates masks when ACPI supplies a range map; otherwise devices keep existing defaults.

## `sources/bpf-next/arch/loongarch/kernel/efi-header.S`
- Purpose/keys: macro generating PE/COFF EFI stub header, optional header, and `.text`/`.data` section table for LoongArch32/64 EFI boot images.
- Deps/role: included into early boot image assembly to make the kernel EFI-loadable.
- Risks/notes: all offsets/sizes are linker-symbol dependent and firmware-visible; PE/COFF header mistakes cause bootloader rejection long before kernel code runs.

## `sources/bpf-next/arch/loongarch/kernel/efi.c`
- Purpose/keys: EFI system-table parsing, config-table discovery (`boot_memmap`, FDT, primary display), runtime-services enablement, sysfb primary-display init, EFI memory-map early init/reservation, and poweroff/runtime policy.
- Deps/role: bridges firmware tables to memblock, runtime services, kdump preservation, sysfb, and optional DT handoff.
- Risks/notes: explicitly reserves EFI boot memmap for kdump correctness; runtime services are gated on both firmware presence and policy. Primary display table is zeroed after copying, suggesting one-shot ownership transfer.

## `sources/bpf-next/arch/loongarch/kernel/elf.c`
- Purpose/keys: stub arch ELF hooks `arch_elf_pt_proc()` and `arch_check_elf()` both returning success.
- Deps/role: satisfies generic ELF loader interfaces for LoongArch without adding extra policy.
- Risks/notes: no arch-specific validation here; any ELF constraints must be enforced elsewhere.
