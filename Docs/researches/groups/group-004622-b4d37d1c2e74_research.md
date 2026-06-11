## `sources/bpf-next/tools/testing/selftests/kselftest_harness.h`
- Purpose: header-only mini test framework for kselftests, providing registration, fixtures, variants, assertions, skip handling, timeout handling, and a `main()` wrapper via `TEST_HARNESS_MAIN`.
- Important symbols: `TEST()/TEST_SIGNAL()`, `FIXTURE()/FIXTURE_SETUP()/FIXTURE_TEARDOWN()/FIXTURE_TEARDOWN_PARENT()`, `FIXTURE_VARIANT_ADD()`, `TEST_F*()`, `XFAIL_ADD()`, assertion/expectation macros, `SKIP()`, `TH_LOG()`, `TEST_TIMEOUT_DEFAULT`.
- Core implementation: tests/fixtures/xfails self-register with constructor priorities; fixture tests fork a child for setup+test and optionally run teardown in parent; timeout enforcement uses `pidfd_open`, `poll`, `waitpid`, and process-group `SIGKILL`.
- Dependencies/integration: depends on `kselftest.h` for KSFT result codes and reporting; shared-memory via `mmap(MAP_SHARED|MAP_ANONYMOUS)` is central to metadata/results propagation across forks.
- Risks: macro-heavy API is non-thread-safe in places (`OPTIONAL_HANDLER`/`trigger`), constructor ordering portability is explicitly shaky, and teardown semantics rely on atomic flagging plus abort-driven ASSERT behavior.
- Study notes: `__run_test()` and `__wait_for_test()` are the execution spine; `TEST_F` wrapper code explains almost all lifecycle details, including why fixture data may need `MAP_SHARED` when teardown runs in parent.

## `sources/bpf-next/tools/testing/selftests/kselftest_harness/Makefile`
- Purpose: build/run metadata for harness selftests.
- Important configuration: `TEST_GEN_PROGS_EXTENDED := harness-selftest`, `TEST_PROGS := harness-selftest.sh`, `TEST_FILES := harness-selftest.expected`, `EXTRA_CLEAN := harness-selftest.seen`.
- Dependencies/integration: includes `../lib.mk`, so actual build/install/test orchestration is delegated to the shared selftests make infrastructure.
- Study notes: this file declares one compiled binary plus one shell-based verifier; the `.expected` golden output is treated as a test asset, not a generated file.

## `sources/bpf-next/tools/testing/selftests/kselftest_harness/harness-selftest.c`
- Purpose: self-test binary that exercises the harness API and edge cases: pass/fail assertions, signal-expected tests, fixture setup/teardown, timeout, setup failure, raw `exit()` result codes, and misuse of low-level ksft result APIs.
- Important symbols: `test_helper()`, standalone `TEST()` cases, `FIXTURE(fixture)` and `FIXTURE(fixture_parent)`, `TEST_F_TIMEOUT`, and the custom `main()` that disables coredumps.
- Dependencies/integration: includes `kselftest_harness.h`; overrides `TH_LOG_STREAM` to `stdout` so output matches the golden file deterministically.
- Risks: several tests intentionally abort/fail/timeout, so output ordering and process behavior are part of the contract; direct calls like `standalone_pass(_metadata)` and `fixture_pass(...)` also validate internal composability assumptions.
- Study notes: this file is effectively executable documentation for harness semantics, especially setup failure and parent-process teardown behavior.

## `sources/bpf-next/tools/testing/selftests/kselftest_harness/harness-selftest.sh`
- Purpose: shell wrapper that runs the selftest binary and diffs its output against the expected transcript.
- Important behavior: `set -e`; executes `harness-selftest > harness-selftest.seen || true`; then `diff -u` against `harness-selftest.expected`.
- Dependencies/integration: relies on the built binary and golden file in the same directory; ignores binary exit status because failures are expected inside the transcript.
- Risks: correctness is tied to exact output stability, including log stream choice and formatting.
- Study notes: the `|| true` is intentional so behavioral verification is based on output, not process exit code.

## `sources/bpf-next/tools/testing/selftests/kselftest_install.sh`
- Purpose: convenience installer script for kselftests.
- Important behavior: enforces execution from the `selftests` top-level directory, chooses default install dir `$(pwd)/kselftest_install` unless an existing target dir is provided, then runs `KSFT_INSTALL_PATH="$install_dir" make install`.
- Dependencies/integration: shells out to the selftests build system; no direct file copying logic exists here.
- Risks: uses backticks/old shell style and depends on current working directory naming; it refuses to create a non-existent destination.
- Study notes: this is a thin wrapper around `make install`, not a general installer framework.

## `sources/bpf-next/tools/testing/selftests/kselftest_module.h`
- Purpose: helper macros for kernel-module-based selftests loaded by kselftest.
- Important symbols: `KSTM_MODULE_GLOBALS()`, `KSTM_CHECK_ZERO(x)`, `kstm_report()`, `KSTM_MODULE_LOADERS(__module)`, and `MODULE_INFO(test, "Y")`.
- Dependencies/integration: depends on in-kernel module APIs (`module_init`, `module_exit`, `pr_info`, `add_taint`); expects a `selftest()` function in the including module.
- Integration role: standardizes pass/fail/skipped accounting and taints the kernel with `TAINT_TEST` when the module is loaded.
- Risks: simplistic check model (`KSTM_CHECK_ZERO`) only treats zero as success; globals are `__initdata`, so intended lifetime is module-init only.
- Study notes: `kstm_report()` defines the externally visible success contract: module init returns `0` on success, `-EINVAL` on any failure.

## `sources/bpf-next/tools/testing/selftests/kvm/Makefile`
- Purpose: KVM selftests entry makefile with architecture gating.
- Important configuration: includes `scripts/subarch.include`, normalizes top-level `ARCH=x86_64` to `x86`, and includes `Makefile.kvm` only for supported architectures (`arm64 s390 riscv x86 x86_64 loongarch`).
- Dependencies/integration: build logic for real tests lives in `Makefile.kvm`; unsupported architectures get empty `all` and `clean` targets.
- Risks: architecture aliasing is deliberate and important for x86 users invoking from top-level selftests.
- Study notes: this file is strictly build routing, not test registration.

## `sources/bpf-next/tools/testing/selftests/kvm/access_tracking_perf_test.c`
- Purpose: KVM performance test for guest memory access tracking, comparing normal access versus access after aging via `page_idle` or multigenerational LRU.
- Important symbols/config: global `iteration`/`iteration_work` synchronization, `overlap_memory_access`, `idle_pages_warn_only`, `use_lru_gen`, `test_pages`, `struct test_params`, and helper paths into `/proc/self/pagemap` and `/sys/kernel/mm/page_idle/bitmap`.
- Dependencies/integration: uses KVM selftest libs (`memstress`, `guest_modes`, `ucall_common`, `kvm_util`) and cgroup/MGLRU helpers (`cgroup_util.h`, `lru_gen_util.h`); optionally runs inside a memory cgroup via `cg_run()`.
- Integration role: creates a memstress VM, starts vCPU threads, times write/read passes, then re-runs after memory aging to quantify access-tracking cost.
- Risks: results depend on host MM behavior and are explicitly lossy; nested virtualization, NUMA balancing, TLB effects, pagevec/LRU timing, and CAP_SYS_ADMIN requirements can all weaken correctness checks.
- Study notes: `pageidle_mark_vcpu_memory_idle()` and `lru_gen_mark_memory_idle()` implement two different aging backends; `access_tracking_unreliable()` explains when the test downgrades failures to warnings.

## `sources/bpf-next/tools/testing/selftests/kvm/arch_timer.c`
- Purpose: common host-side driver for arch timer IRQ tests across multiple vCPUs, including optional vCPU migration across physical CPUs.
- Important symbols/config: global `test_args`, `vcpus[]`, `vcpu_shared_data[]`, `vcpu_done_map`, `test_vcpu_run()`, `test_vcpu_migration()`, `parse_args()`.
- Dependencies/integration: depends on `timer_test.h` for VM/guest-specific hooks (`test_vm_create()`, `test_vm_cleanup()`) and shared argument layout; uses `ucall_common` for guest completion/assert reporting.
- Integration role: spawns one pthread per vCPU, optionally a migration thread, then waits for guest exits and interprets `UCALL_SYNC/DONE/ABORT`.
- Risks: concurrent migration and completion are synchronized only by a bitmap plus mutex; assumes any guest exit means that vCPU is “done” for the test.
- Study notes: this file is framework glue, not timer logic itself; architecture-specific guest code is in `arm64/arch_timer.c`.

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/aarch32_id_regs.c`
- Purpose: verifies that on AArch64-only systems, AArch32 ID register views are RAZ/WI or invariant-zero from both guest and userspace.
- Important symbols: `guest_main()`, `raz_wi_reg_ids[]`, `raz_invariant_reg_ids[]`, `test_user_raz_wi()`, `test_user_raz_invariant()`, `vcpu_aarch64_only()`.
- Dependencies/integration: uses KVM register access helpers (`vcpu_get_reg`, `vcpu_set_reg`, `__vcpu_set_reg`) and guest assertion/ucall framework.
- Risks: splits behavior into “write ignored but allowed” versus “write rejected with `EINVAL`”; the distinction is ABI-relevant and easy to regress.
- Study notes: `vcpu_aarch64_only()` gates execution based on `ID_AA64PFR0_EL1.EL0`; the guest path only checks reads, while userspace checks both get/set behavior.

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/arch_timer.c`
- Purpose: arm64 guest/VM implementation for timer IRQ testing of virtual and physical timers using both CVAL and TVAL programming paths.
- Important symbols: `enum guest_stage`, `guest_configure_timer_action()`, `guest_validate_irq()`, `guest_irq_handler()`, `guest_run_stage()`, `test_vm_create()`.
- Dependencies/integration: plugs into the common `kvm/arch_timer.c` driver through `test_vm_create()`/`test_vm_cleanup()`; depends on GIC, timer, descriptor-table, and `sync_global_to_guest()` helpers.
- Integration role: builds a VGICv3 VM, installs guest IRQ handlers, optionally programs counter offsets with `KVM_ARM_SET_COUNTER_OFFSET`, and exposes timer IRQ numbers plus `test_args` to the guest.
- Risks: timing-sensitive assertions depend on `timer_err_margin_us`; global counter-offset support is conditional on `KVM_CAP_COUNTER_OFFSET`.
- Study notes: `guest_validate_irq()` is the key semantic check: correct IRQ, timer condition met, `ISTATUS` set, and iteration count advances.

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/arch_timer_edge_cases.c`
- Purpose: exhaustive arm64 timer edge-case suite covering past/future timers, oversized TVAL behavior, counter moves, reprogramming, repeated firing, masking, migration-assisted waits, and userspace-driven counter manipulation.
- Important symbols/config: `CVAL_MAX`, `TVAL_MAX/MIN`, `shared_data`, `enum sync_cmd`, `sleep_method[]`, `irq_wait_method[]`, `guest_irq_handler()`, many `test_*` helpers, `handle_sync()`.
- Dependencies/integration: uses GIC/VGIC, timer helpers, guest sync ucalls, and host-side vCPU register injection (`KVM_REG_ARM_{P}TIMER_CNT`).
- Integration role: guest asks userspace to sleep, yield, migrate, or set counters via `GUEST_SYNC_ARGS`; host loop interprets commands and resumes execution.
- Risks: many waits have no intrinsic timeout and rely on outer runner timeouts; behavior is highly timing- and architecture-sensitive.
- Study notes: the test matrix is organized by reusable templates (`test_set_cnt_after_xval`, `test_xval_check_no_irq`, `test_reprogramming_timer`), which is the easiest way to understand coverage.

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/at.c`
- Purpose: tests KVM’s emulation of `AT` translation instructions in EL2&0 and EL1&0 regimes, with and without hardware access-flag update support.
- Important symbols: `test_at_insn` macro, `test_at()`, `guest_code()`, `handle_sync()`, `ptep_hva`, `CLEAR_ACCESS_FLAG`.
- Dependencies/integration: requires `KVM_CAP_ARM_EL2`; manipulates guest and host page tables via `virt_map()`, `virt_get_pte_hva_at_level()`, and `vm_mem_region_reload()`.
- Integration role: guest requests host to clear stage-1 access flag and reload the PT memslot so KVM may need the slow path; then executes `AT` and validates `PAR_EL1`.
- Risks: relies on precise page-table/access-flag state and on disabling stage-2 before EL1 tests; speculative AF setting is explicitly mitigated but still central to determinism.
- Study notes: `copy_el2_to_el1()` plus `HCR_EL2`/`VTCR_EL2` manipulation explains how the same stage-1 context is reused across EL2 and EL1 tests.

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/debug-exceptions.c`
- Purpose: broad arm64 debug exception coverage for software breakpoints, hardware breakpoints, watchpoints, single-step, OS lock interactions, linked/context-aware breakpoints, and userspace-driven single-step over `KVM_RUN`.
- Important symbols: register programming macros (`GEN_DEBUG_WRITE_REG`), `reset_debug_state()`, `install_hw_bp()/install_wp()/install_ss()/install_*_ctx()`, guest exception handlers, `test_single_step_from_userspace()`, `test_guest_debug_exceptions_all()`.
- Dependencies/integration: depends on descriptor-table/sync-handler installation, low-level system register access, and KVM guest-debug UAPI (`KVM_GUESTDBG_*`).
- Integration role: one path validates guest-handled exceptions; a separate path validates userspace single-step exits (`KVM_EXIT_DEBUG`) while the guest touches debug registers.
- Risks: correctness depends on host-exposed debug resource counts from `ID_AA64DFR0_EL1`; exclusive-access interactions are explicitly avoided in the single-step guest due to forward-progress hazards.
- Study notes: the file is both functional test and ABI coverage for KVM’s debug virtualization; `debug_version()` and the BRP/WRP/CTX loops define the supported search space.

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/external_aborts.c`
- Purpose: validates arm64 userspace injection and delivery of external data aborts and SError conditions, including MMIO aborts, NISV behavior, S1PTW aborts, EASE routing, and AMO/EL2 interactions.
- Important symbols: `MMIO_ADDR`, `EXPECTED_SERROR_ISS`, `vm_create_with_dabt_handler()`, `vcpu_inject_sea()`, `vcpu_inject_serror()`, targeted guest snippets such as `test_mmio_abort_guest()`, `test_serror_guest()`, `test_s1ptw_abort_guest()`.
- Dependencies/integration: uses KVM vCPU events UAPI, `KVM_CAP_ARM_NISV_TO_USER`, system-register inspection, custom exception handlers, and direct PTE corruption for S1PTW testing.
- Integration role: each top-level `test_*()` creates a dedicated VM/vCPU, injects pending exceptions or malformed mappings, and checks guest-visible ESR/FAR/PC semantics.
- Risks: many checks are feature-gated by host/guest RAS or DF2 support; exception routing depends on architectural details like masking and `SCTLR2_EL1.EASE`.
- Study notes: `__vcpu_run_expect()` is the common host-side expectation helper; the separation between “unexpected_*_handler” and “expect_*_handler” clarifies intended fault paths.

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/get-reg-list.c`
- Purpose: regression test support for `KVM_GET_REG_LIST` on arm64, with blessed register sets for multiple vCPU feature combinations.
- Important symbols/config: `feat_id_regs[]` feature gating table, `filter_reg()`, `check_supported_feat_reg()`, `check_reject_set()`, `finalize_vcpu()`, `print_reg()`, large register arrays (`base_regs`, `pmu_regs`, `vregs`, `sve_regs`, `pauth_*`, `el2_regs`), and `vcpu_configs[]`.
- Dependencies/integration: depends on KVM register-ID encodings, feature bits in ID registers, and helper structs like `vcpu_reg_list`/`vcpu_reg_sublist` defined elsewhere.
- Integration role: encodes the expected ABI surface for multiple finalized/non-finalized vCPU configurations: PMU, SVE, pointer auth, EL2, EL2_E2H0.
- Risks: the blessed lists are hand-maintained and highly sensitive to kernel ABI drift; comments call out known oddities such as swapped definitions for timer register IDs.
- Study notes: `print_reg()` and `*_id_to_str()` are introspection/debug aids for regenerating or auditing blessed lists; the sublist macros are the quickest way to see feature composition.

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/hello_el2.c`
- Purpose: minimal EL2 guest smoke test for KVM running with `E2H=RES1`.
- Important symbols: `guest_code()` checks `CurrentEL`, `HCR_EL2.E2H`, `ID_AA64MMFR1_EL1.VH`, and `ID_AA64MMFR4_EL1.E2H0`; `main()` enables `KVM_ARM_VCPU_HAS_EL2`.
- Dependencies/integration: depends on `KVM_CAP_ARM_EL2`, `aarch64_vcpu_add()`, and guest sysreg helpers.
- Integration role: verifies a basic EL2 guest can run and that KVM exposes coherent architectural feature state.
- Risks: the test explicitly tolerates implementation-defined ID trapping behavior around FGT/E2H description, so assertions branch on `E2H0`.
- Study notes: this is a compact capability sanity check, useful as a baseline before more complex EL2 tests.

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/host_sve.c`
- Purpose: verifies host-side SVE predicate register state survives signal save/restore and repeated `KVM_RUN` transitions.
- Important symbols: `guest_code()` emits `UCALL_NONE` ten times, `handle_sigill()`, `register_sigill_handler()`, `do_sve_roundtrip()`, `test_run()`.
- Dependencies/integration: checks host `HWCAP_SVE` with `getauxval()`, uses inline SVE assembly plus a deliberate `udf #0` to force signal delivery, and runs a trivial guest VM only to stress host context switching through KVM.
- Integration role: this is primarily a host-kernel/KVM host-save-restore test, not a guest SVE feature test.
- Risks: relies on signal handler correctness and inline assembly clobber behavior; it intentionally does not validate guest SVE.
- Study notes: the key invariant is predicate bit count before/after the SIGILL roundtrip; repeated calls around `vcpu_run()` probe KVM host context preservation.

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/hypercalls.c`
- Purpose: validates arm64 pseudo-firmware bitmap register interface and exposure/masking of related SMCCC hypercalls.
- Important symbols/config: firmware register metadata in `fw_reg_info[]`, stage machine `enum test_stage`, hypercall tables `hvc_info[]` / `false_hvc_info[]`, `steal_time_init()`, `test_fw_regs_before_vm_start()`, `test_fw_regs_after_vm_start()`.
- Dependencies/integration: uses `KVM_REG_ARM_*_BMAP` fw registers, SMCCC helpers, and KVM private time configuration via `KVM_ARM_VCPU_PVTIME_CTRL`.
- Integration role: checks fw bitmap register reset values and mutability before first run, verifies they become `EBUSY` after run, and then validates guest-visible hypercall support across disabled/enabled/false-query stages.
- Risks: behavior is tied to KVM ABI for feature register writability and SMCCC filtering; stage progression deliberately recreates the VM mid-test.
- Study notes: `test_guest_stage()` is the state machine pivot; `guest_test_hvc()` encodes the expected “supported vs `SMCCC_RET_NOT_SUPPORTED`” contract.

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/idreg-idst.c`
- Purpose: checks FEAT_IDST handling by accessing selected ID-space registers that should trap as `SYS64` instead of UNDEF.
- Important symbols: `sys64`/`undef` flags, `check_sr_read()` macro, handlers `guest_sys64_handler()` and `guest_undef_handler()`, `test_guest_feat_idst()`.
- Dependencies/integration: installs sync handlers for `ESR_ELx_EC_SYS64` and `ESR_ELx_EC_UNKNOWN`; gates on `ID_AA64MMFR2_EL1.IDS`.
- Risks: the test intentionally creates a VM “with no MTE, no SME, no CCIDX” only by default configuration; visible expectations are limited to trap class, not returned values.
- Study notes: this is a narrow trap-behavior test, not a register-value test.

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/kvm-uuid.c`
- Purpose: verifies KVM’s vendor hypervisor UID SMCCC response matches the hardcoded expected UUID words.
- Important symbols: four `ARM_SMCCC_VENDOR_HYP_UID_KVM_REG_*` constants and `guest_code()` calling `ARM_SMCCC_VENDOR_HYP_CALL_UID_FUNC_ID`.
- Dependencies/integration: uses SMCCC guest helper and KVM guest execution loop.
- Risks: constants are intentionally duplicated locally to detect breakage in shared headers or implementation; even “cleanup” refactors would defeat the test’s purpose.
- Study notes: very small but ABI-sensitive; it protects a stable external identifier.

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/no-vgic.c`
- Purpose: ensures that on GICv3/GICv5-capable systems, not configuring a virtual GIC causes the corresponding guest system registers/instructions to UNDEF and feature ID registers to advertise absence.
- Important symbols: `handled` flag, `check_sr_*` and `check_gicv5_*` macros, `guest_code_gicv3()`, `guest_code_gicv5()`, `guest_undef_handler()`, `test_guest_no_vgic()`.
- Dependencies/integration: uses `test_disable_default_vgic()` to suppress automatic VGIC setup, then probes ID registers and many ICC/GICv5 operations.
- Integration role: validates KVM’s runtime hiding of interrupt-controller features when userspace omits VGIC configuration.
- Risks: one exception is documented for `ICC_SRE_EL1`, which may be RAO/WI and non-trappable; the test treats it specially instead of forcing a trap.
- Study notes: the file checks both architectural advertisement and operational failure paths, which is stronger than just probing sysreg accesses.

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/page_fault_test.c`
- Purpose: large matrix test for arm64 stage-2 fault handling across access types, punched holes, userfaultfd demand paging, dirty logging, read-only memslots, no-syndrome accesses, exec, `AT`, `dc zva`, and LSE CAS.
- Important symbols/config: `struct test_desc`, command bits (`CMD_*`), guest operations (`guest_read64`, `guest_write64`, `guest_at`, `guest_exec`, etc.), UFFD plumbing, MMIO handlers, dirty-log checks, and macro-generated test table entries.
- Dependencies/integration: uses KVM selftest VM/memslot helpers, guest modes, `userfaultfd_util.h`, custom abort handlers, direct guest PTE mapping via `TEST_PTE_GVA`, and ELF loading into the VM.
- Integration role: each table entry defines guest preparation, host-side hole marking, optional UFFD/MMIO/failure handlers, and expected event counts; `run_test()` instantiates a fresh VM per mode and test.
- Risks: extremely stateful and combinatorial; correctness depends on subtle differences between syndrome/no-syndrome exits, PT-walk writes, AF behavior, and backing-source semantics.
- Study notes: the macro-generated `tests[]` is the real spec; understanding `handle_cmd()` and `vcpu_run_loop()` makes the host/guest handshake clear.

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/psci_test.c`
- Purpose: tests KVM’s PSCI implementation for `CPU_ON`, `SYSTEM_SUSPEND`, and `SYSTEM_OFF2`.
- Important symbols: PSCI wrapper helpers (`psci_cpu_on`, `psci_affinity_info`, `psci_system_suspend`, `psci_system_off2`, `psci_features`), `setup_vm()`, `assert_vcpu_reset()`, and separate host/guest test pairs.
- Dependencies/integration: creates two PSCI-enabled vCPUs with `KVM_ARM_VCPU_PSCI_0_2`; uses `KVM_EXIT_SYSTEM_EVENT`, `KVM_CAP_ARM_SYSTEM_SUSPEND`, MP-state control, and PSCI version register reads.
- Integration role: validates both guest-returned PSCI values and host-observed KVM exits/side effects, especially reset state after `CPU_ON` and shutdown/suspend event metadata.
- Risks: `SYSTEM_OFF2` test depends on PSCI v1.3 exposure and on KVM translating a normally terminal call into resumable shutdown events for testing.
- Study notes: `host_test_system_off2()` explicitly restarts the vCPU after each shutdown event, which is central to covering both alias forms of hibernate-off.

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/sea_to_user.c`
- Purpose: end-to-end test for `KVM_CAP_ARM_SEA_TO_USER`, using real EINJ-injected host memory poison to force a guest SEA, then injecting a synthetic SEA back into the guest.
- Important symbols/config: EINJ sysfs/debugfs paths, page translation helpers (`translate_hva_to_hpa`), SIGBUS skip handler, `guest_code()`, `expect_sea_handler()`, `run_vm()`, and `vm_create_with_sea_handler()`.
- Dependencies/integration: depends on host firmware/kernel EINJ support, hugepage-backed guest memory, `KVM_EXIT_ARM_SEA`, and vCPU event injection for synchronous external aborts.
- Integration role: host injects a recoverable uncorrectable memory error into the guest backing page, runs until KVM exits to userspace with SEA metadata, validates ESR/GVA/GPA fields, then reinjects SEA so the guest exception handler can validate guest-visible state.
- Risks: heavily environment-dependent; tests skip if EINJ or APEI behavior is not suitable, and host APEI claiming SEA diverts control via SIGBUS.
- Study notes: this is one of the more ABI- and platform-sensitive tests in the set; `run_vm()` documents the precise expectations for `kvm_run.arm_sea` fields and `FnV`/GPA-valid behavior.
