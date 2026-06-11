## `sources/bpf-next/tools/testing/selftests/kvm/lib/sparsebit.c`
- Purpose: implements a 64-bit-index sparse bitset for KVM selftests, optimized for both sparse and mostly-set ranges by storing BST nodes with a 32-bit `mask` plus a contiguous tail `num_after`.
- Important symbols/config: `struct node`, `struct sparsebit`, `MASK_BITS`, `node_find/add/split/reduce/rm()`, query APIs like `sparsebit_next_set()` / `sparsebit_next_clear()`, bulk mutators `sparsebit_set_num()` / `sparsebit_clear_num()`, diagnostics `sparsebit_dump()` and `sparsebit_validate_internal()`. `num_set == 0` is overloaded to mean either none set or all set, disambiguated by `root`.
- Dependencies/integration/risk/study notes: used as a generic range tracker elsewhere in selftests; depends on `test_util.h` assertions and GCC bit builtins. Core risk is invariant fragility: many paths temporarily violate representation rules and rely on `node_reduce()` to restore them, tree balancing is explicitly unhandled, and wraparound edge cases are managed with asserts rather than graceful recovery. Study `node_split()` + `node_reduce()` first, then bulk range ops, then the validator.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/string_override.c`
- Purpose: provides local `memcmp`, `memcpy`, `memset`, and `strnlen` implementations so guest code never resolves PLT/libc helpers that are unsafe/unavailable in selftests guest environments.
- Important symbols/config: plain bytewise loops only; no architecture-specific acceleration, no aliasing tricks, no overlap-safe `memmove`.
- Dependencies/integration/risk/study notes: intentionally tiny runtime substrate for guest objects. Main risk is semantic minimalism: only these helpers are covered, and `memcpy` behavior remains undefined for overlap just like libc. Study as guest-runtime plumbing, not as a performance layer.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/test_util.c`
- Purpose: shared host-side utility layer for parsing, timing, sysfs/proc probing, backing-memory source metadata, string formatting, and a guest-usable PRNG.
- Important symbols/config: `expect_sigbus_jmpbuf`/handler, `new_guest_random_state()` and `guest_random_u32()`, `parse_size()`, timespec helpers, THP/NUMA/hugetlb probes, `vm_mem_backing_src_alias()` and `get_backing_src_pagesz()`, `atoi_paranoid()`, `strdup_printf()`, `sys_get_cur_clocksource()`.
- Dependencies/integration/risk/study notes: central support code for many tests; relies on `TEST_ASSERT/TEST_FAIL`, `/sys` and `/proc` file formats, Linux `MAP_HUGE_*` constants, and KVM mem-source enums from headers. Risks are environment sensitivity and abrupt exits/skips on missing kernel features. Study backing-source helpers and parser/assertion style because many tests build CLI and host capability logic on them.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/ucall_common.c`
- Purpose: architecture-neutral guest-to-host “ucall” transport built around a per-VM shared pool of `struct ucall` slots, with arch-specific signaling hooks.
- Important symbols/config: `struct ucall_header`, `ucall_init()`, `ucall_alloc()/ucall_free()`, `ucall_assert()`, `ucall_fmt()`, variadic `ucall()`, `get_ucall()`, and `GUEST_UCALL_FAILED` sentinel for allocation failure.
- Dependencies/integration/risk/study notes: depends on `kvm_util.h`, `ucall_common.h`, bitmap/atomic primitives, and arch glue `ucall_arch_*()`. Integration role is fundamental: most guest tests report `GUEST_SYNC`, `GUEST_DONE`, `GUEST_ASSERT`, and printf-like data through this layer. Risk is bounded slot count (`KVM_MAX_VCPUS`) and dependence on correct per-vCPU slot release; failed allocation deliberately forces a special host-visible failure path.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/userfaultfd_util.c`
- Purpose: helper for KVM demand-paging tests using `userfaultfd`, with one or more reader threads that service page-fault events via a caller-provided handler.
- Important symbols/config: guarded by `#ifdef __NR_userfaultfd`; `uffd_setup_demand_paging()`, `uffd_stop_demand_paging()`, thread entry `uffd_handler_thread_fn()`, `UFFDIO_REGISTER_MODE_MINOR` vs missing-fault mode, epoll-based multiplexing of uffd and shutdown pipes.
- Dependencies/integration/risk/study notes: integrates with memstress/demand-paging tests; relies on Linux `userfaultfd`, epoll, pthreads, and external `uffd_handler_t`. Risks are Linux-kernel feature dependence, thread/FD cleanup complexity, and handler correctness being entirely delegated to the caller. Study the expected ioctl mask check to see how mode-specific assumptions are enforced.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/x86/apic.c`
- Purpose: tiny x86 guest-side helpers to disable APIC and enable xAPIC/x2APIC modes according to SDM requirements.
- Important symbols/config: `apic_disable()`, `xapic_enable()`, `x2apic_enable()`, APICBASE MSR bits `ENABLE`/`EXTD`, and `APIC_SPIV_APIC_ENABLED`.
- Dependencies/integration/risk/study notes: depends on `apic.h` for MSR/register helpers and constants; used by x86 guest test code that needs explicit LAPIC mode setup. Risk is direct MSR/register mutation with no feature probing here; callers must ensure hardware/KVM support and execution context are valid.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/x86/handlers.S`
- Purpose: assembly exception-entry shim for x86 guests that saves GPRs, calls `route_exception`, restores state, discards vector/error code, and returns with `iretq`.
- Important symbols/config: `handle_exception`, generated wrapper table `idt_handlers`, `HANDLERS` macro emitting 256 stubs, explicit handling of vectors with and without hardware error codes.
- Dependencies/integration/risk/study notes: tightly coupled with `processor.c`’s IDT setup and `struct ex_regs` stack layout expected by `route_exception()`. Risk is ABI brittleness: any mismatch in pushed register order, error-code handling, or handler table layout breaks exception dispatch silently and catastrophically. Study alongside `vm_init_descriptor_tables()` and `route_exception()`.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/x86/hyperv.c`
- Purpose: x86 Hyper-V support helpers for fetching supported Hyper-V CPUID leaves, applying them to vCPUs, allocating guest Hyper-V assist pages, and enabling VP assist.
- Important symbols/config: `kvm_get_supported_hv_cpuid()`, `vcpu_set_hv_cpuid()`, `vcpu_get_supported_hv_cpuid()`, `kvm_hv_cpu_has()`, `vcpu_alloc_hyperv_test_pages()`, `enable_vp_assist()`.
- Dependencies/integration/risk/study notes: integrates with KVM Hyper-V capability ioctls and x86 VM helpers; merges generic supported CPUID with Hyper-V CPUID while intentionally dropping KVM’s own `0x400000xx` leaves. Risks are cached global CPUID state, no synchronization around one-time initialization, and implicit dependency on current_vp_assist global consumers elsewhere.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/x86/memstress.c`
- Purpose: x86-specific nested-virtualization extension for generic memstress tests, bouncing L1 guests into L2 before running the common memory-stressing guest code.
- Important symbols/config: `memstress_l2_guest_code()`, asm label `memstress_l2_guest_entry`, `l1_vmx_code()`, `l1_svm_code()`, `memstress_nested_pages()`, `memstress_setup_ept_mappings()`, `memstress_setup_nested()`.
- Dependencies/integration/risk/study notes: depends on generic `memstress_guest_code()` plus VMX/SVM helpers, nested MMU mapping, and TDP. Risk is architecture assumptions: requires TDP and 1G EPT mappings, picks VMX vs SVM from host CPUID, and hardcodes small L2 stack size. Study as a bridge layer between generic memstress and nested-x86 plumbing.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/x86/pmu.c`
- Purpose: defines canonical PMU event arrays for Intel and AMD Zen tests and computes an errata mask for known overcounting behaviors on certain Intel Atom-family CPUs.
- Important symbols/config: `intel_pmu_arch_events[]`, `amd_pmu_zen_events[]`, `get_pmu_errata()`, global `pmu_errata_mask`, `kvm_init_pmu_errata()`.
- Dependencies/integration/risk/study notes: used by x86 PMU tests and synced into guests from `processor.c`. Risk is model-table maintenance: correctness depends on CPU family/model enumeration staying current, and unsupported/newer models silently fall back to zero errata mask. Study as policy/data, not mechanism.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/x86/processor.c`
- Purpose: main x86 selftest architecture layer for VM/vCPU initialization, page-table construction, CPUID/MSR/state management, exception routing, dump helpers, TDP setup, guest address limits, and assorted x86-specific utilities.
- Important symbols/config: global host feature flags, descriptor-table setup via `vm_init_descriptor_tables()`, page-table builders `virt_arch_pgd_alloc()`, `__virt_pg_map()`, `virt_map_level()`, TDP helpers `vm_enable_tdp()` / `tdp_map()` / `tdp_identity_map_*()`, vCPU init paths `vm_arch_vcpu_add()` / `vcpu_init_cpuid()` / `vcpu_init_sregs()` / `vcpu_init_xcrs()`, exception dispatch `route_exception()`, state migration `vcpu_save_state()` / `vcpu_load_state()`, hypercall helpers, and address-limit logic `vm_compute_max_gfn()`.
- Dependencies/integration/risk/study notes: this is the x86 backbone tying together sparsebit tracking, KVM ioctls, SEV/SVM/VMX/PMU/SMM helpers, descriptor assembly stubs, and guest global synchronization. Risks are high because many subsystems meet here: protected-guest restrictions, CPUID cache coherence, page-table-level assumptions, hugepage/tdp interactions, and arch_prctl-based XSAVE permission ordering. Study in slices: exception/IDT path, MMU mapping path, then vCPU creation/state APIs.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/x86/sev.c`
- Purpose: SEV/SEV-ES/SNP guest lifecycle helpers for VM initialization, launch/update/finish flows, and encryption of protected guest memory ranges.
- Important symbols/config: `encrypt_region()`, `sev_vm_init()`, `sev_es_vm_init()`, `snp_vm_init()`, `sev_vm_launch*()`, `snp_vm_launch_*()`, `vm_sev_create_with_one_vcpu()`, `vm_sev_launch()`. The code iterates `protected_phy_pages` sparsebit ranges and switches behavior for SNP vs legacy SEV.
- Dependencies/integration/risk/study notes: depends on KVM SEV ioctls, per-region `protected_phy_pages`, `vm_mem_set_private()`, and SNP/SEV launch-update helpers. Risks are subtle memory-state correctness and ordering: encryption only touches pages marked protected, protected page tables become unreadable to host (`is_pt_protected`), and behavior differs significantly between VM types. Study `encrypt_region()` first because it explains how sparsebit-backed page metadata drives launch updates.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/x86/svm.c`
- Purpose: nested SVM support layer that allocates guest SVM control pages, initializes VMCB state, enables NPT, and enters/exits L2 guests with handwritten assembly.
- Important symbols/config: `vcpu_alloc_svm()`, `vm_enable_npt()`, `generic_svm_setup()`, globals `guest_regs` and `rflags`, asm save/restore macros, `run_guest()`, and `open_sev_dev_path_or_exit()`.
- Dependencies/integration/risk/study notes: integrates with x86 processor helpers, SEV device access, and nested memstress/tests. Risk centers on raw VMCB/asm manipulation: register save layout, intercept bitmap choices, host EFER/CR state capture, and global scratch state make it easy to break nested tests with small ABI changes. Study `generic_svm_setup()` and `run_guest()` together.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/x86/ucall.c`
- Purpose: x86 implementation of architecture-specific ucall transport using a PIO exit on port `0x1000`.
- Important symbols/config: `UCALL_PIO_PORT`, `ucall_arch_do_ucall()`, `ucall_arch_get_ucall()`, and the explicit “HORRIFIC_L2_UCALL_CLOBBER_HACK” that saves/restores registers around the `in` instruction.
- Dependencies/integration/risk/study notes: plugs into `ucall_common.c` and KVM’s x86 `KVM_EXIT_IO` path. Major risk is its reliance on a nested-VMX register-clobber workaround; if guest/host assumptions change, ucalls from L2 are fragile. Study this if debugging mysterious guest sync/assert failures under nested x86.

## `sources/bpf-next/tools/testing/selftests/kvm/lib/x86/vmx.c`
- Purpose: nested VMX support layer for EPT initialization, VMXON/VMCS setup, optional enlightened VMCS enablement, and per-vCPU VMX scratch-page allocation.
- Important symbols/config: `vm_enable_ept()`, `vcpu_alloc_vmx()`, `prepare_for_vmx_operation()`, `load_vmcs()`, `prepare_vmcs()`, `ept_1g_pages_supported()`, `kvm_cpu_has_ept()`, `prepare_virtualize_apic_accesses()`, globals `enable_evmcs`, `current_evmcs`, `current_vp_assist`.
- Dependencies/integration/risk/study notes: depends on x86 processor helpers, Hyper-V assist structures, and direct VMX MSR/VMCS operations. Risks include strict MSR/control-bit legality, only 4-level EPT support, and heavy dependence on the current host execution state when cloning host fields into guest/host VMCS state. Study control-field initialization and EPTP composition first.

## `sources/bpf-next/tools/testing/selftests/kvm/loongarch/arch_timer.c`
- Purpose: LoongArch guest timer test covering periodic, one-shot, emulated-idle, and monotonic counter behavior using CSR timer registers and guest IRQ handling.
- Important symbols/config: `do_idle()`, `guest_irq_handler()`, `guest_test_period_timer()`, `guest_test_oneshot_timer()`, `guest_test_emulate_timer()`, `guest_time_count_test()`, `guest_code()`, `test_vm_create()`. Uses `CSR_TCFG_PERIOD`, `INT_TI`, `CSR_TINTCLR_TI`, and shared `test_args` / `vcpu_shared_data`.
- Dependencies/integration/risk/study notes: integrates timer helpers, LoongArch CSR accessors, exception-table setup, and ucall completion. Risk is timing sensitivity: correctness depends on configurable error margins and assumes timer/IRQ virtualization latencies stay within bounds. Study the IRQ handler first because the periodic vs one-shot split is encoded there.

## `sources/bpf-next/tools/testing/selftests/kvm/loongarch/pmu_test.c`
- Purpose: end-to-end LoongArch PMU selftest that validates basic event counting and PMI delivery inside a guest.
- Important symbols/config: host capability probes `has_pmu_support()` / `dump_pmu_caps()`, guest paths `guest_pmu_base_test()` and `guest_pmu_interrupt_test()`, guest IRQ handler updating `pmu_irq_count`, VM-side `KVM_HAS_DEVICE_ATTR` check for `KVM_LOONGARCH_VM_FEAT_PMU`.
- Dependencies/integration/risk/study notes: depends on LoongArch PMU CSR definitions, guest exception plumbing, and ucall-based host loop. Risks are hardcoded expectations (`pmnum == 3`, threshold constants, loop-count heuristics) and environment dependence on host PMU/KVM feature enablement. Study it as a concrete example of combining host feature gating with guest CSR validation.

## `sources/bpf-next/tools/testing/selftests/kvm/memslot_modification_stress_test.c`
- Purpose: stress test for concurrent guest execution while the host repeatedly adds and removes a dummy memslot adjacent to the memstress region.
- Important symbols/config: `vcpu_worker()` loops on `_vcpu_run()` and accepts only `UCALL_SYNC`, `add_remove_memslot()` toggles `DUMMY_MEMSLOT_INDEX`, CLI-controlled `test_params`, and `run_test()` using `memstress_create_vm()` plus optional x86 slot-zap quirk disablement.
- Dependencies/integration/risk/study notes: built atop generic memstress, guest-mode iteration, and KVM memslot APIs. Risk is mostly concurrency/environmental: failures are timing-sensitive, and behavior differs if `KVM_X86_QUIRK_SLOT_ZAP_ALL` is disabled. Study as a minimal harness for memslot churn, not as a correctness oracle for guest memory contents.

## `sources/bpf-next/tools/testing/selftests/kvm/memslot_perf_test.c`
- Purpose: benchmark suite measuring performance of memslot map, unmap, move, and read/write scenarios with a cooperating guest and a synchronizing host.
- Important symbols/config: `struct vm_data`, shared `struct sync_area`, guest workloads `guest_code_test_memslot_*()`, host loops `test_memslot_*_loop()`, preparation helpers for slot layout and move tests, and `tests[]` describing benchmark variants.
- Dependencies/integration/risk/study notes: depends on KVM memslot operations, semaphores/pthreads/atomics, host HVA/GPA translation helpers, and arch-specific MMIO behavior. Risks include benchmark sensitivity to page size, slot counts, host scheduling, and x86-only quirk toggles; many assertions guard setup invariants because the benchmark geometry is delicate. Study `prepare_vm()` plus one test pair like `guest_code_test_memslot_map()`/`test_memslot_map_loop()` to understand the host-guest handshake model.

## `sources/bpf-next/tools/testing/selftests/kvm/mmu_stress_test.c`
- Purpose: multi-vCPU MMU stress test that exercises large-memory writes, MMU context reset, mprotect-to-read-only faults, recovery after re-enabling writes, and teardown of many memslots.
- Important symbols/config: guest phases in `guest_code()`, host/worker synchronization via `atomic_t rendezvous`, per-vCPU worker `vcpu_worker()`, `spawn_workers()`, `rendezvous_with_vcpus()`, CLI sizing of memory and slot geometry, and x86/arm64-specific fault-skipping logic after `EFAULT`.
- Dependencies/integration/risk/study notes: relies on guest sync ucalls, memfd-backed slot mapping, host `mprotect`, and KVM behavior on write faults to read-only userspace memory. Risks are explicitly arch-dependent: only x86/arm64 validate repeated fault skipping, x86 toggles `CR0.WP` to force MMU reset, and the test intentionally exits without full cleanup to exercise notifier release paths. Study the stage comments; they are the real test spec.

## `sources/bpf-next/tools/testing/selftests/kvm/pre_fault_memory_test.c`
- Purpose: validates `KVM_PRE_FAULT_MEMORY`, including racing memslot deletion/recreation, partial-range prefault semantics, and behavior for private/protected memory configurations.
- Important symbols/config: `delete_slot_worker()`, `pre_fault_memory()` retry loop handling `EINTR`, expected leftover-byte checks, `__test_pre_fault_memory()` setting up a high-GPA test slot and optionally `KVM_MEM_GUEST_MEMFD`, and `main()` gating on `KVM_CAP_PRE_FAULT_MEMORY`.
- Dependencies/integration/risk/study notes: depends on recent KVM prefault ioctl support, pthread-based memslot racing, and optional x86 protected VM types. Risks are semantic and version-sensitive: the test assumes specific progress/error behavior (`size` shrinks on success, `ENOENT` for beyond-slot/MMIO cases) and uses slot recreation to stabilize results. Study the prefault retry logic; it encodes the expected userspace contract.

## `sources/bpf-next/tools/testing/selftests/kvm/riscv/arch_timer.c`
- Purpose: RISC-V SSTC timer interrupt test validating guest `vstimecmp`-driven timer IRQ delivery and timing accuracy across multiple vCPUs.
- Important symbols/config: `timer_irq` defaulting to `IRQ_S_TIMER`, `guest_irq_handler()`, `guest_run()`, `guest_code()`, `test_vm_create()` requiring `KVM_RISCV_ISA_EXT_SSTC`, vector-table initialization, and guest timer frequency sync via `RISCV_TIMER_REG(frequency)`.
- Dependencies/integration/risk/study notes: integrates RISC-V vector-table helpers, timer helpers, shared test args/data, and ucalls. Risk is timing sensitivity similar to other timer tests, plus hard dependency on SSTC availability. Study `test_vm_create()` because it shows the required RISC-V guest IRQ setup sequence.

## `sources/bpf-next/tools/testing/selftests/kvm/riscv/ebreak_test.c`
- Purpose: verifies RISC-V `ebreak` behavior with and without `KVM_GUESTDBG_ENABLE`: first breakpoint should exit to userspace, second should be handled by the guest exception handler.
- Important symbols/config: inline guest labels `sw_bp_1`/`sw_bp_2`, shared `sw_bp_addr`, `guest_breakpoint_handler()` advancing `regs->epc` by 4, `vcpu_guest_debug_set()`, and host assertions on `KVM_EXIT_DEBUG` plus final `UCALL_DONE`.
- Dependencies/integration/risk/study notes: depends on RISC-V vector tables, guest debug capability, and predictable 4-byte `ebreak` encoding via `.option norvc`. Risk is ISA/ABI sensitivity: the test deliberately disables compressed instructions so EPC increments remain fixed. Study as a compact example of mixing userspace debug exits with guest-resident exception handling.
