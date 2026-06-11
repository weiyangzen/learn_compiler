## `sources/bpf-next/arch/s390/kvm/kvm-s390.h`
- Purpose: central s390 KVM internal header. It defines lightweight helpers/macros used across intercept, interrupt, PV, VSIE, PCI, and debug paths, plus the public cross-file function declarations for the s390 KVM submodules.
- Important symbols: `kvm_s390_fpu_store/load()` switch between classic FP and vector register save/restore; `KVM_EVENT`/`VM_EVENT`/`VCPU_EVENT`/`KVM_UV_EVENT` standardize debug output; CPU-state helpers (`kvm_s390_set/clear/test_cpuflags`, `is_vcpu_stopped`, `is_vcpu_idle`); instruction decode helpers (`kvm_s390_get_base_disp_*`, `kvm_s390_get_regs_rre`); PSW/feature helpers (`kvm_s390_set_psw_cc`, `test_kvm_facility`, `test_kvm_cpu_feat`); PV helpers like `__kvm_s390_pv_destroy_page()`.
- Dependencies: pulls in generic KVM headers plus s390 facility/SCLP/processor headers and local `dat.h`, `gmap.h`. Many helpers assume `vcpu->arch.sie_block`, `vcpu->run`, and s390 low-level primitives exist and are valid.
- Integration role: this is the glue header for the whole `arch/s390/kvm` subtree. It exposes the module boundaries: `interrupt.c`, `intercept.c`, `priv.c`, `vsie.c`, `sigp.c`, `diag.c`, `pv.c`, `guestdbg.c`, and PCI/GISA-related code.
- Risks: many helpers directly manipulate SIE-block fields and decode instruction parameter blocks (`ipb`) by bit slicing; misuse would create subtle architectural bugs. Several helpers have lock/context assumptions embedded in comments only, especially PV page destruction and bulk VCPU block/unblock helpers.
- Study notes: follow this header first when reading s390 KVM because it defines the vocabulary: SIE block access, facility gating, guest prefix management, program interrupt injection, PV lifecycle entry points, and GISA/GIB hooks.

## `sources/bpf-next/arch/s390/kvm/pci.c`
- Purpose: implements s390 KVM PCI passthrough support, especially adapter event notification (AEN) forwarding and interpreted PCI device registration to a guest.
- Important symbols: global `aift` state; AEN init/teardown (`kvm_s390_pci_aen_init`, `kvm_s390_pci_aen_exit`, `zpci_setup_aipb`, `zpci_reset_aipb`); per-device IRQ forwarding (`kvm_s390_pci_aif_enable/disable`, `kvm_zpci_set_airq`, `kvm_zpci_clear_airq`); KVM/device attachment (`kvm_s390_pci_register_kvm`, `kvm_s390_pci_unregister_kvm`, `kvm_s390_pci_zpci_op`).
- Dependencies: depends on generic KVM, s390 zPCI host interfaces (`zpci_*`, `airq_iv_*`, `SIC_*`), SCLP capability bits, `kvm-s390.h`, and local `pci.h`. It also relies on KVM memory translation/pinning (`gfn_to_hva`, `pin_user_pages_fast`) and GISC registration helpers not defined here.
- Integration role: bridges a host `zpci_dev` into a KVM guest by storing guest identity (`gisa`), managing guest-owned AIBV/AISB pages, rewriting guest FIB data to host-usable physical addresses, and registering host callbacks through `zpci_kvm_hook`.
- Risks: heavy lifetime/locking complexity. `aift_lock` and `gait_lock` protect different layers; guest pages are pinned and separately accounted against `locked_vm`/`pinned_vm`; partial failures must unpin and unaccount correctly. There is also subtle reuse of firmware-registered AEN state across KVM module reloads.
- Study notes: the core data flow is “guest userspace issues zpci op -> FIB fields are pinned/rebased -> GAITE/AIFT state is populated -> host CLP modify function call enables forwarding”. Read enable/disable as a pair; many correctness properties live in their rollback logic.

## `sources/bpf-next/arch/s390/kvm/pci.h`
- Purpose: shared types and small helpers for s390 KVM PCI passthrough.
- Important symbols: `struct kvm_zdev` binds a `zpci_dev` to a `struct kvm` and cached `zpci_fib`; `struct zpci_gaite` is the per-summary-bit forwarding entry; `struct zpci_aift` owns global AEN forwarding tables and locks; `kvm_s390_pci_interp_allowed()` performs machine/config capability gating.
- Dependencies: generic KVM/PCI headers plus s390 airq/cpu APIs. `kvm_s390_pci_interp_allowed()` depends on `get_cpu_id()` and multiple `sclp.has_*` capability flags.
- Integration role: defines the shared layout consumed by `pci.c` and any interrupt-forwarding path that needs to map summary bits back to `struct kvm`.
- Risks: interpretation is denied on specific machine IDs even if feature bits look present; that policy is encoded here, so changes in supported hardware require updating this switch.
- Study notes: `kvm_s390_pci_si_to_kvm()` is the fast lookup from summary-interruption bit to guest, guarded by `CONFIG_VFIO_PCI_ZDEV_KVM` and `aift->kzdev` validity.

## `sources/bpf-next/arch/s390/kvm/priv.c`
- Purpose: emulates or dispatches intercepted privileged instructions for s390 guests.
- Important symbols: instruction handlers for facilities and privileged ops, including `handle_ri`, `handle_gs`, `handle_set_clock`, prefix ops, storage-key ops (`handle_iske`, `handle_rrbe`, `handle_sske`), I/O-related ops (`handle_tpi`, `handle_tsch`, `handle_io_inst`), PQAP, STSI/STFL/STIDP, PSW loads, PFMF/ESSA, control-register loads/stores, TPROT, and SCKPF/PTFF. Dispatchers: `kvm_s390_handle_aa/b2/b9/eb/e3/e5/01`, plus exported `is_valid_psw`, `kvm_s390_skey_check_enable`.
- Dependencies: guest memory access helpers (`read_guest`, `write_guest`, `write_guest_lc`), MMU/dat helpers, facility tests, tracepoints, interrupt injection helpers, PV state queries, and gmap/address translation code.
- Integration role: this is the main architectural emulation layer when SIE does not interpret an instruction. It either lazily enables hardware interpretation bits, fully emulates behavior in-kernel, or prepares a userspace exit (`-EREMOTE`, `-EOPNOTSUPP`) for CSS/STSI/SIGP-like higher-level handling.
- Risks: many handlers mix architectural validation, guest address translation, storage-key semantics, and lock ordering. `handle_set_clock()` explicitly uses a retry path to avoid vcpu-lock vs kvm-lock inversion. ESSA/SSKE/PFMF loops retry on `-ENOMEM` MMU-cache pressure, so logic bugs here can livelock.
- Study notes: the dispatch functions are the best map of intercepted opcode families. For each instruction, watch for three recurring outcomes: inject a program interrupt, retry by rewinding PSW, or exit to userspace.

## `sources/bpf-next/arch/s390/kvm/pv.c`
- Purpose: manages s390 Protected Virtualization (PV) / Ultravisor-backed guest lifecycle, memory conversion, CPU protection, teardown, dump, and cleanup.
- Important symbols: protection-state queries (`kvm_s390_pv_is_protected`, `kvm_s390_pv_cpu_is_protected`); secure-page path (`kvm_s390_pv_make_secure`, `kvm_s390_pv_convert_to_secure`, `kvm_s390_pv_destroy_page`); VM/CPU lifecycle (`kvm_s390_pv_init_vm`, `kvm_s390_pv_deinit_vm`, `kvm_s390_pv_set_aside`, `kvm_s390_pv_deinit_aside_vm`, `kvm_s390_pv_deinit_cleanup_all`, `kvm_s390_pv_create_cpu`, `kvm_s390_pv_destroy_cpu`); import/unpack and dump helpers.
- Dependencies: Ultravisor APIs (`uv_call`, `uv_cmd_nodata`, UV control blocks, `uv_info`), MMU notifier infrastructure, gmap/PV destroy helpers, guest fault-in paths, folio/page APIs, and KVM locks/srcu conventions.
- Integration role: this file is the state machine for turning a normal s390 KVM guest into a protected one, including allocating UV-owned metadata storage, registering MMU cleanup, converting pages to secure storage, creating protected vCPUs, and cleaning up leftovers after asynchronous teardown.
- Risks: failure semantics are intentionally asymmetric. Several error paths intentionally leak memory on “impossible” UV failures because secure memory is no longer safely reclaimable. There is also complex deferred-cleanup state via `set_aside` and `need_cleanup`, plus nuanced rules around exporting shared pages before import-like operations.
- Study notes: read the lifecycle in order: `pv_init_vm` -> `pv_create_cpu` -> page conversion/unpack -> dump/deinit paths. The comments are unusually important here because lock rules and cleanup guarantees are not obvious from code alone.

## `sources/bpf-next/arch/s390/kvm/sigp.c`
- Purpose: handles SIGP inter-CPU communication instructions and SIGP partial-execution intercepts for s390 guests.
- Important symbols: order-specific helpers such as `__sigp_sense`, `__sigp_external_call`, `__sigp_stop`, `__sigp_stop_and_store_status`, `__sigp_set_prefix`, `__sigp_store_status_at_addr`, `__sigp_sense_running`, and preparation stubs that intentionally defer start/reset/unknown orders to userspace. Main entry points: `kvm_s390_handle_sigp` and `kvm_s390_handle_sigp_pei`.
- Dependencies: KVM interrupt injection helpers, `kvm_get_vcpu_by_id`, CPU flag helpers from `kvm-s390.h`, guest memory/status storage functions, tracepoints, and userspace-policy bits like `kvm->arch.user_sigp`.
- Integration role: translates SIGP architectural orders into local IRQ injections, status-code writes in guest registers, or userspace exits. It also enforces busy semantics when stop/restart requests are outstanding so later orders cannot observe transient state incorrectly.
- Risks: correctness depends on architectural condition codes and status-word encoding, not just return values. Busy handling is subtle and intentionally lock-light for some checks. Some orders are partly in-kernel and partly userspace-mediated depending on `user_sigp`.
- Study notes: the main split is “safe/simple orders handled in kernel” versus “orders requiring higher-level orchestration handled in userspace.” Follow `handle_sigp_dst()` for that boundary.

## `sources/bpf-next/arch/s390/kvm/trace-s390.h`
- Purpose: defines `TRACE_EVENT`s for higher-level s390 KVM VM/VCPU lifecycle, interrupt injection/delivery, CSS/AIS, reset, and gmap-notifier activity.
- Important symbols: events for VM/VCPU create/destroy/start-stop, interrupt injection (`kvm_s390_inject_vm`, `kvm_s390_inject_vcpu`, `kvm_s390_deliver_interrupt`), reset requests, stop requests, CSS enabling, AIS mode changes, adapter I/O suppression, and gmap notifications. `kvm_s390_int_type` and `get_irq_name()` map interrupt IDs to readable text.
- Dependencies: Linux tracepoint machinery plus constants/macros from KVM s390 interrupt definitions included indirectly by compilation context.
- Integration role: provides human-readable tracing for runtime analysis; it complements the debug-event macros in `kvm-s390.h` but is intended for ftrace/perf style tooling.
- Risks: symbolic mappings must stay aligned with interrupt enum values; otherwise traces become misleading rather than failing loudly.
- Study notes: this file is useful when correlating VM-level interrupt flow or CSS/AIS behavior; it is less instruction-focused than `trace.h`.

## `sources/bpf-next/arch/s390/kvm/trace.h`
- Purpose: defines lower-level, vCPU-centric s390 KVM tracepoints, especially SIE entry/exit and intercepted-instruction handling.
- Important symbols: common VCPU trace-field macros (`VCPU_*_COMMON`) mirror the `VCPU_EVENT` debug format; events include storage-key instructions, pfault init/done, SIE entry/fault/exit, intercepted instruction/program/validity conditions, and instruction-specific traces for SIGP, DIAG, control-register loads/stores, prefix/STAP/STFL/STSI/STHYI, and operation exceptions.
- Dependencies: Linux tracepoints plus s390 decoder headers (`asm/dis.h`, `asm/sie.h`) for symbolic instruction/intercept names.
- Integration role: this is the detailed execution-level tracing surface for privileged instruction handling and intercept analysis.
- Risks: trace event payloads reconstruct decoded instruction words from `ipa`/`ipb`; any divergence from actual hardware encoding logic would confuse offline analysis.
- Study notes: pair these events with `priv.c`, `sigp.c`, and intercept handlers. Many handlers emit both debug events and tracepoints; the tracepoints are richer for tooling.

## `sources/bpf-next/arch/s390/kvm/vsie.c`
- Purpose: implements nested virtualization support (“vSIE”) for s390 by shadowing a guest-provided SIE control block and running guest-3 under a host-managed shadow gmap/SIE block.
- Important symbols: `struct vsie_page` is the core per-shadow-page cache containing shadow SCB, pinned original SCB, satellite block GPAs, shadow crypto/facility state, and cached shadow gmap. Major flows: SCB validation/shadowing (`prepare_cpuflags`, `shadow_crycb`, `shadow_scb`, `unshadow_scb`), prefix/shadow-gmap management (`map_prefix`, `acquire_gmap_shadow`, `release_gmap_shadow`, `kvm_s390_vsie_gmap_notifier`), block pinning (`pin_scb`, `pin_blocks`), execution (`do_vsie_run`, `vsie_run`), and cache lifecycle (`get_vsie_page`, `kvm_s390_vsie_init/destroy/kick`).
- Dependencies: deep dependency on KVM/gmap internals, SIE structures, facility bits, guest address accessors, machine-check reinjection, and CPU-feature policies.
- Integration role: this file virtualizes the virtualization engine itself. It mediates what guest-2 is allowed to expose to guest-3 by masking control bits, pinning or shadowing referenced blocks, translating faults back into guest-2 program interrupts/intercepts, and coordinating with shadow gmapped memory.
- Risks: extremely stateful and concurrency-sensitive. `vsie_page` reuse is keyed by SCB GPA and protected by an in-use bit plus radix tree; shadow gmap validity can race with unshadowing; many validity intercept reason codes are hand-coded. Prefix mapping and TX/GS/RI/vector-related satellite blocks have strict alignment and feature dependencies.
- Study notes: start from `kvm_s390_handle_vsie()`, then trace `shadow_scb()` and `vsie_run()`. The overall pattern is “pin original SCB -> shadow/filter capabilities -> run shadow SIE -> unshadow results back.”

## `sources/bpf-next/arch/s390/lib/Makefile`
- Purpose: build manifest for `arch/s390/lib`.
- Important configuration: always builds `delay.o`, `string.o`, `uaccess.o`, `find.o`, `spinlock.o`, `tishift.o`, `csum-partial.o`, and `mem.o`; conditionally builds probe helpers, unwind/module/kprobe selftests, error injection, and `expoline.o`.
- Dependencies: gated by `CONFIG_KPROBES`, `CONFIG_UPROBES`, `CONFIG_S390_KPROBES_SANITY_TEST`, `CONFIG_S390_UNWIND_SELFTEST`, `CONFIG_S390_MODULES_SANITY_TEST`, `CONFIG_FUNCTION_ERROR_INJECTION`, and `CONFIG_EXPOLINE_EXTERN`.
- Integration role: shows which architecture support routines are linked as generic lib symbols versus `obj-y` implementation objects and which selftests are available as modules/tests.
- Risks: `KASAN_SANITIZE_uaccess.o := n` is deliberate; removing it would create false positives due to special user-space address handling.
- Study notes: this Makefile is a good inventory of the low-level s390 support surface and its selftest coverage.

## `sources/bpf-next/arch/s390/lib/csum-partial.c`
- Purpose: optimized checksum and checksum+copy routines for s390, with vector acceleration when available.
- Important symbols: internal `csum_copy()` selects between scalar `cksm()` and vector path; exported APIs are `csum_partial()` and `csum_partial_copy_nocheck()`.
- Dependencies: s390 FPU/vector APIs (`kernel_fpu_begin/end`, `fpu_v*` helpers), `cpu_has_vx()`, and generic export infrastructure.
- Integration role: supplies architecture-specific implementations used by networking and other checksum consumers.
- Risks: vector path assumes careful chunking and explicit register save/restore around kernel FPU use. The fallback path calls `cksm(dst, ...)`, so when `copy == false` `dst` is actually `NULL` in the caller; from context, the intended data operand is effectively `src`, so correctness depends on `cksm()` semantics and the current code shape deserves scrutiny.
- Study notes: the vector code reduces four partial checksum lanes (`v16`-`v19`) and handles tail bytes with `vll`/`vstl`; this is classic “bulk loop + tail + reduction” architecture code.

## `sources/bpf-next/arch/s390/lib/delay.c`
- Purpose: implements s390 delay primitives.
- Important symbols: `__delay()` is a simple branch-count loop; `delay_loop()` is TOD-clock based; exported `__udelay()` and `__ndelay()` convert units into TOD deltas.
- Dependencies: TOD clock helpers from `asm/timex.h`, `do_div`, and generic delay/export interfaces.
- Integration role: provides architecture hooks behind generic kernel busy-wait APIs.
- Risks: `__delay()` explicitly does not promise real time, only loop count. `__udelay()`/`__ndelay()` depend on TOD scaling constants (`<<12`, `<<9 / 125`), so portability is purely architectural.
- Study notes: s390 prefers TOD-clock polling for real delay functions, not pure calibrated loops.

## `sources/bpf-next/arch/s390/lib/error-inject.c`
- Purpose: architecture hook for function error injection.
- Important symbols: `override_function_with_return()` rewrites `regs->psw.addr` to the saved return address in `gprs[14]`, emulating `br 14`; marked `NOKPROBE_SYMBOL`.
- Dependencies: s390 `pt_regs`, kprobes, and generic error-injection infrastructure.
- Integration role: lets error injection force an immediate return from a probed function on s390.
- Risks: assumes entry register state matches normal calling convention; misuse outside the expected probe-on-entry context would corrupt control flow.
- Study notes: very small file, but ABI-relevant because it codifies how “skip function body” is represented on s390.

## `sources/bpf-next/arch/s390/lib/expoline.S`
- Purpose: emits external branch-thunk symbols for expoline/speculation mitigation support.
- Important symbols: `GEN_ALL_BR_THUNK_EXTERN` iterates registers `%r1`..`%r15` and expands `GEN_BR_THUNK_EXTERN`.
- Dependencies: `asm/nospec-insn.h` macros and linker-visible thunk naming conventions.
- Integration role: supplies thunk entry points when `CONFIG_EXPOLINE_EXTERN` is enabled.
- Risks: entirely macro-driven; correctness depends on included nospec macro definitions and assembler expansion.
- Study notes: this file is a declaration/emission shim, not the thunk algorithm itself.

## `sources/bpf-next/arch/s390/lib/find.c`
- Purpose: implements inverted-bit-order bit scanning helpers for s390’s MSB0-oriented bit numbering.
- Important symbols: `find_first_bit_inv()` and `find_next_bit_inv()`, both exported.
- Dependencies: generic bitops/compiler helpers; uses `__fls()` and architecture-specific numbering convention.
- Integration role: supports subsystems that want hardware-natural bitmap semantics rather than LSB0 indexing.
- Risks: easy to misuse if callers assume generic Linux bit numbering; the `^ (BITS_PER_LONG - 1)` transform is the key semantic inversion.
- Study notes: comments explain the numbering model clearly; read them before using the functions.

## `sources/bpf-next/arch/s390/lib/mem.S`
- Purpose: hand-written assembly implementations of `memmove`, `memset`, `memcpy`, and fixed-width memset helpers.
- Important symbols: exported `__memmove`/`memmove`, `__memset`/`memset`, `__memcpy`/`memcpy`, and `__memset16/32/64`. Uses `mvc`, `xc`, `stc`, and generated branch thunks.
- Dependencies: s390 assembly/linkage macros and nospec branch thunk support.
- Integration role: performance-critical libc-like primitives used throughout the kernel.
- Risks: overlap handling in `memmove` is manual and reverse-copy path is byte-by-byte. The implementation relies on `exrl` against tiny template instructions for remainders, which is compact but opaque.
- Study notes: the file distinguishes zero-fill from nonzero fill in `memset` because `xc` is preferred for clears; that is the main architecture-specific optimization choice.

## `sources/bpf-next/arch/s390/lib/probes.c`
- Purpose: shared helper logic for kprobes and uprobes instruction validation/fixup on s390.
- Important symbols: `probe_is_prohibited_opcode()` rejects instructions unsafe for probing; `probe_get_fixup_type()` classifies branch/return semantics for post-single-step recovery; `probe_is_insn_relative_long()` detects RIL-b/RIL-c style instructions that need modification.
- Dependencies: s390 instruction decoder helpers from `asm/dis.h` and probe definitions from `asm/kprobes.h`.
- Integration role: forms the policy layer that decides where probes may be placed and how execution state must be repaired afterward.
- Risks: instruction tables are hard-coded by opcode. Architectural additions require updating these classifiers or probes may become unsafe or unsupported.
- Study notes: this file is the architectural reason behind several selftests in `test_kprobes*`.

## `sources/bpf-next/arch/s390/lib/spinlock.c`
- Purpose: out-of-line implementation of s390 queued/classic spinlocks and rwlock wait paths, plus tunable retry behavior.
- Important symbols: `spin_retry` with boot param/sysctl plumbing; per-CPU `struct spin_wait` queue nodes; queued lock path (`arch_spin_lock_queued`), classic path (`arch_spin_lock_classic`), top-level `arch_spin_lock_wait`, `arch_spin_trylock_retry`, rwlock wait helpers, and `arch_spin_relax`.
- Dependencies: SMP/percpu/lowcore helpers, virtualization preemption detection (`arch_vcpu_is_preempted`, `smp_yield_cpu`), alternative instructions (`NIAI` facility 49), sysctl/init infrastructure.
- Integration role: provides the architecture-specific slow paths behind generic spin/rw locks, with special behavior when CPUs are virtualized or dedicated.
- Risks: lock word layout is encoded manually with bit masks/offsets. The queued path has nontrivial stealing and handoff rules, plus yield heuristics keyed to LPAR/virtual CPU state. Small mistakes would cause starvation or deadlock.
- Study notes: the code has two distinct performance models: queued locking for dedicated CPUs and classic spinning otherwise. That split is central to understanding the implementation.

## `sources/bpf-next/arch/s390/lib/string.c`
- Purpose: optimized string/memory search/compare routines using s390 string instructions.
- Important symbols: helper scanners `__strend()`/`__strnend()`, and exported implementations of `strlen`, `strnlen`, `strcat`, `strlcat`, `strncat`, `strcmp`, `strstr`, `memchr`, `memcmp`, and `memscan` when the corresponding `__HAVE_ARCH_*` macros are enabled.
- Dependencies: inline assembly using `srst`, `mvst`, `clst`, `clcle`, plus generic string headers and export plumbing.
- Integration role: architecture overrides for common libc-style routines.
- Risks: availability is compile-time gated by `__HAVE_ARCH_*`; behavior depends on low-level string instructions and condition-code handling. `clcle()` wraps a somewhat uncommon compare primitive via register-pair setup.
- Study notes: `strstr()` is a simple scan using `clcle()` for fixed-length substring comparison; it is straightforward rather than algorithmically fancy.

## `sources/bpf-next/arch/s390/lib/test_kprobes.c`
- Purpose: KUnit tests validating that invalid kprobe offsets are rejected on s390.
- Important symbols: `setup_kprobe()`, `test_kprobe_offset()`, four test cases covering odd alignment and mid-instruction offsets, and the `kprobes_test_s390` suite.
- Dependencies: KUnit, kprobes, and symbol/offset fixtures declared in `test_kprobes.h`/`test_kprobes_asm.S`.
- Integration role: regression coverage for architecture-specific probe placement rules enforced in `probes.c`.
- Risks: only validates registration success/failure, not runtime single-step/fixup behavior.
- Study notes: each test first registers at offset 0 successfully, then expects `-EINVAL` at the problematic offset.

## `sources/bpf-next/arch/s390/lib/test_kprobes.h`
- Purpose: shared declarations for the kprobe offset selftests.
- Important symbols: extern offset symbols for each assembly fixture target.
- Dependencies: generated/defined by `test_kprobes_asm.S`.
- Integration role: lets the C KUnit test refer to assembly-computed bad offsets.
- Risks: none beyond keeping fixture names synchronized.
- Study notes: minimal ABI bridge between the C test and assembly fixtures.

## `sources/bpf-next/arch/s390/lib/test_kprobes_asm.S`
- Purpose: assembly fixtures used by the kprobe registration selftests.
- Important symbols: `KPROBES_TARGET_START/END` macros define probe targets and companion `*_offs` data symbols; targets model odd address, 4-byte instruction interior, and both halves of a 6-byte instruction.
- Dependencies: s390 linkage/ftrace macros.
- Integration role: provides precise byte offsets that should be rejected by kprobe registration logic.
- Risks: fixture correctness depends on exact instruction encodings and label placement.
- Study notes: `SYM_DATA(name##_offs, .quad 1b - name)` is how the assembly calculates the forbidden offset exposed to C.

## `sources/bpf-next/arch/s390/lib/test_modules.c`
- Purpose: KUnit test verifying that modules with many relocations resolve and load correctly.
- Important symbols: `test_modules_many_vmlinux_relocs()` calls 10,000 helper functions via the `REPEAT_10000` macro and checks the arithmetic sum `49995000`.
- Dependencies: KUnit and helper declarations from `test_modules.h`; actual helper implementations live in `test_modules_helpers.c`.
- Integration role: sanity test for relocation handling at large symbol counts.
- Risks: narrow scope; it exercises mass relocation/import, not broader module loader correctness.
- Study notes: the sum is deterministic because each helper returns its index value.

## `sources/bpf-next/arch/s390/lib/test_modules.h`
- Purpose: macro metaprogramming support for the “many relocations” module selftest.
- Important symbols: nested `REPEAT_10000` family to expand a callback macro over 0..9999, and `DECLARE_RETURN(i)` declarations for all helper functions.
- Dependencies: consumed by both the test and helper-implementation TU.
- Integration role: generates a large exported symbol surface without hand-writing it.
- Risks: macro-heavy and difficult to debug, but intentionally so for scale.
- Study notes: this file is purely compile-time expansion machinery.

## `sources/bpf-next/arch/s390/lib/test_modules_helpers.c`
- Purpose: defines and exports the 10,000 helper functions used by the module relocation selftest.
- Important symbols: `DEFINE_RETURN(i)` returns `1##i - 10000`, yielding numeric `i`, and exports each symbol with `EXPORT_SYMBOL_GPL`.
- Dependencies: macro list from `test_modules.h`, export infrastructure.
- Integration role: creates the relocation-heavy symbol set that the test module imports/calls.
- Risks: compile size and symbol-table volume are intentional here.
- Study notes: the token-pasting trick `1##i - 10000` is how the helpers compute their index without runtime parsing.

## `sources/bpf-next/arch/s390/lib/test_unwind.c`
- Purpose: extensive KUnit test suite for `unwind_for_each_frame()` across many execution contexts on s390.
- Important symbols: core verifier `test_unwind()`; state carrier `struct unwindme`; many execution modes via `UWM_*` flags; coverage for current task, parked thread, IRQ/timer context, switched stack, kprobe, kprobe-on-ftrace, ftrace, kretprobe, and kretprobe handler paths; parameterized KUnit generation with `KUNIT_ARRAY_PARAM`.
- Dependencies: unwinder API, KUnit, kthreads/completions/timers, kallsyms, ftrace, kprobes, IRQ helpers, and arch-specific fake-regs/ftrace register access.
- Integration role: stress-tests unwinder correctness and reliability across ordinary and instrumentation-heavy stack shapes, including ensuring `unwindme_func2` is followed by `unwindme_func1` and excluding `arch_rethook_trampoline`.
- Risks: test complexity is high. It conditionally skips based on config, uses global mutable state (`unwindme`, `current_test`), and depends on symbol names in kallsyms output.
- Study notes: the parameter matrix is the key artifact; it systematically varies `regs`, explicit `sp`, caller-start mode, alternate stack, and instrumentation context.

## `sources/bpf-next/arch/s390/lib/tishift.S`
- Purpose: runtime helpers for 128-bit integer shifts on s390.
- Important symbols: exported `__ashlti3`, `__ashrti3`, and `__lshrti3`.
- Dependencies: assembly linkage/export macros and branch-thunk support.
- Integration role: compiler runtime support for `__int128` shift operations when generated by C code.
- Risks: correctness hinges on cross-64-bit-boundary handling; the code manually splits the 128-bit value across `%r0/%r1` and branches on shift count relative to 64.
- Study notes: classic libgcc-style helpers, but provided in arch code for kernel use.

## `sources/bpf-next/arch/s390/lib/uaccess.c`
- Purpose: architecture-specific user-memory atomic compare-exchange helpers using storage keys and s390 compare-and-swap instructions.
- Important symbols: internal `__cmpxchg_key_small()` for subword operations with masking/retry, and exported `__cmpxchg_key1/2/4/8/16()`. `debug_user_asce()` is a `CONFIG_DEBUG_ENTRY` diagnostic that panics on incorrect user ASCE setup.
- Dependencies: user-access infrastructure, storage-key support (`spka`, `SKEY_REGION`, `skey_regions_initialize()`), exception-table macros, and s390 CAS instructions (`cs`, `csg`, `cdsg`).
- Integration role: provides fault-tolerant atomic operations on user memory under a specified storage key, including exception recovery via extable fixups.
- Risks: highly ABI- and machine-specific inline asm. The subword helper retries masked CAS up to `CMPXCHG_USER_KEY_MAX_LOOPS` and can return `-EAGAIN`; callers must be prepared for that. Correct restoration of `PAGE_DEFAULT_KEY` is critical.
- Study notes: this file is a good example of s390’s storage-key model interacting with user access, not just raw page permissions.

## `sources/bpf-next/arch/s390/mm/Makefile`
- Purpose: build manifest for the s390 MM subsystem.
- Important configuration: always builds core MM objects (`init.o`, `fault.o`, `mmap.o`, `vmem.o`, `pgtable.o`, etc.); conditionally adds CMM, debug virtual address helpers, hugepage support, pagetable dump, pfault support, and `gmap_helpers.o` whenever KVM is built.
- Dependencies: Kconfig switches such as `CONFIG_CMM`, `CONFIG_DEBUG_VIRTUAL`, `CONFIG_HUGETLB_PAGE`, `CONFIG_PTDUMP`, `CONFIG_PFAULT`, and `CONFIG_KVM`.
- Integration role: shows that gmap helper code is treated as MM support rather than KVM-local support, which matters when tracing dependencies of nested virtualization and guest mapping code.
- Risks: none beyond standard build gating.
- Study notes: the `obj-$(subst m,y,$(CONFIG_KVM))` pattern forces `gmap_helpers.o` in for built-in or modular KVM.

## `sources/bpf-next/arch/s390/mm/cmm.c`
- Purpose: implements the s390 Collaborative Memory Management (CMM) interface for cooperative page surrender/reuse, including optional IUCV/SMSG control.
- Important symbols: page-tracking lists via `struct cmm_page_array`; global targets/counters (`cmm_pages*`, `cmm_timed_pages*`); worker thread `cmm_thread`; page donation/reclaim helpers (`cmm_alloc_pages`, `cmm_free_pages`); timeout timer; OOM notifier; sysctl handlers for `cmm_pages`, `cmm_timed_pages`, `cmm_timeout`; optional `cmm_smsg_target()` for SMSG commands.
- Dependencies: page allocation/freeing, `diag10_range()` to hand pages to the hypervisor, kthread/timer/sysctl/OOM-notifier infrastructure, and optional `drivers/s390/net/smsgiucv.h` when `CONFIG_CMM_IUCV` is enabled.
- Integration role: acts as a guest-side balloon-like mechanism controlled locally via sysctl/module params or remotely via SMSG, with both persistent and timed page surrender.
- Risks: uses global mutable state and linked lists of surrendered pages; mis-sizing or message misuse can starve the guest. Timed reclaim and OOM reclaim interact through shared targets and a background thread, so state transitions are nontrivial.
- Study notes: the key lifecycle is “allocate page -> `diag10_range` donate -> remember address in page-array list -> later free back normally.” The timed-page path is just the same mechanism with a decay timer on the target count.
