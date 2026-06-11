## `sources/bpf-next/tools/testing/selftests/kvm/riscv/get-reg-list.c`
- Purpose: RISC-V `KVM_GET_REG_LIST` regression data/model file; it defines the “blessed” register sets, feature-specific sublists, and helper callbacks used to normalize host-dependent register visibility.
- Key pieces: `filter_reg()` hides ISA/SBI extension registers and conditionally hides AIA CSRs; `finalize_vcpu()` disables default extensions, records non-disableable ISA bits in `isa_ext_cant_disable[]`, and re-enables per-sublist features; `override_vector_reg_size()` rewrites vector register IDs at runtime from `vlenb`; `print_reg()` plus the many `*_id_to_str()` helpers decode opaque reg IDs for diagnostics.
- Dependencies / risks / notes: heavily coupled to KVM RISC-V UAPI macros from `processor.h` and selftest helpers from `kvm_util.h`; the long static tables (`base_regs`, `*_regs`, macro-generated `config_*`) will drift as new registers/extensions land; study `vcpu_configs[]` and the macro families first, because that array is the file’s effective manifest.

## `sources/bpf-next/tools/testing/selftests/kvm/riscv/sbi_pmu_test.c`
- Purpose: guest/host selftest for RISC-V SBI PMU support, covering presence probing, counter discovery, event counting, snapshot shared memory, and overflow interrupt handling.
- Key pieces: guest-side PMU helpers wrap `sbi_ecall()` (`start_counter()`, `stop_counter()`, `get_counter_index()`, `read_counter()`); `guest_illegal_exception_handler()` validates that raw CSR access to HW counters traps as expected; snapshot mode uses `snapshot_gva`/`snapshot_gpa` with `SBI_EXT_PMU_SNAPSHOT_SET_SHMEM`; host wrappers (`test_vm_*`) create VMs, install handlers, export globals, and gate tests on SBI/ISA capabilities.
- Dependencies / risks / notes: depends on SBI PMU, SBI version >= 2.0 for snapshot, and `SSCOFPMF` for overflow tests; overflow path is explicitly platform-sensitive and may fail where cycle/instruction overflow is unsupported; global state such as `counter_mask_available`, `ctrinfo_arr`, and `vcpu_shared_irq_count` is reset manually, so test isolation matters.

## `sources/bpf-next/tools/testing/selftests/kvm/rseq_test.c`
- Purpose: stress test for host `rseq` CPU-id correctness while a KVM vCPU thread is repeatedly migrated across CPUs during `KVM_RUN`.
- Key pieces: `migration_worker()` cycles affinity across `possible_mask`, toggles `seq_cnt` around `sched_setaffinity()`, and sleeps 1-10us to widen interesting timing windows; the main loop runs a trivial guest that exits via `GUEST_SYNC`, then compares `sys_getcpu()` with `rseq_current_cpu_raw()` while verifying `seq_cnt` stability.
- Dependencies / risks / notes: depends on bundled `../rseq/rseq.c`, pthreads, affinity APIs, and KVM selftests; this is intentionally timing-dependent and mitigates flakiness with very high migration counts plus optional `/dev/cpu_dma_latency`; the key study point is the odd/even `seq_cnt` protocol, which makes races observable without needing guest architecture-specific exits.

## `sources/bpf-next/tools/testing/selftests/kvm/s390/cmma_test.c`
- Purpose: validates s390 CMMA migration behavior: enabling CMMA, migration-mode gating, dirty-tracking requirements, `KVM_S390_GET_CMMA_BITS`, and hole-skipping semantics across memslots.
- Key pieces: guest assembly uses `ESSA` to dirty CMMA metadata (`guest_do_one_essa()`, `guest_dirty_test_data()`); host setup creates a main memslot plus a discontiguous test memslot, enables CMMA/migration/dirty logging, and queries CMMA state via `vm_get_cmma_bits()` / `query_cmma_range()`; assertions focus on returned `start_gfn`, `count`, and `remaining`.
- Dependencies / risks / notes: tightly bound to s390 VM attrs (`KVM_S390_VM_MEM_ENABLE_CMMA`, migration attrs, `KVM_S390_GET_CMMA_BITS`); hardcoded intercept details in `assert_exit_was_hypercall()` and expected stable-state byte values make it ABI-sensitive; the most important behavior is that migration mode turns off automatically when a memslot lacks dirty logging.

## `sources/bpf-next/tools/testing/selftests/kvm/s390/cpumodel_subfuncs_test.c`
- Purpose: compares CPU subfunction bitmaps returned by KVM’s CPU-model ioctl with direct machine-query instructions executed in userspace.
- Key pieces: `get_cpu_machine_subfuntions()` fetches `struct kvm_s390_vm_cpu_subfunc`; each `test_*_asm_block()` emits the corresponding query instruction (`PLO`, `KM*`, `KIMD`, `KDSA`, `SORTL`, `DFLTCC`, `PFCR`, etc.); `testlist[]` ties each bitmap to its facility bit and expected byte-array size.
- Dependencies / risks / notes: depends on `facility.h` for `test_facility()` and raw s390 instruction encodings; the test assumes KVM currently exposes unmasked machine query data, which the comment calls out as an implementation detail; for study, start with `testlist[]`, because it is the matrix of instruction family, backing bitmap, and facility gate.

## `sources/bpf-next/tools/testing/selftests/kvm/s390/debug_test.c`
- Purpose: checks s390 guest single-step behavior across program and supervisor-call interruptions, including cases that involve userspace/KVM emulation paths.
- Key pieces: `test_step_int_1()` builds a VM, patches lowcore new-PSW slots, enables `KVM_GUESTDBG_SINGLESTEP`, and enters the guest; small inline assembly snippets trigger specific events (`diag`, `iske`, `lctl`, `svc`, invalid op); `test_step_pgm_diag()` additionally injects a program interrupt with `KVM_S390_IRQ`.
- Dependencies / risks / notes: depends on lowcore layout constants, SIE intercept codes, and guest debug UAPI; hardcoded PSW and intercept expectations make it architecture-ABI specific; the core integration point is verifying that emulation paths do not consume the debug trap that should land in userspace as `KVM_EXIT_DEBUG`.

## `sources/bpf-next/tools/testing/selftests/kvm/s390/irq_routing.c`
- Purpose: narrow s390 IRQ-routing validation for adapter-routing offset bounds.
- Key pieces: builds one `KVM_IRQ_ROUTING_S390_ADAPTER` entry, sets `summary_addr`/`ind_addr` to an allocated area, then tests `summary_offset` and `ind_offset` just outside and just inside the allowed page range via `KVM_SET_GSI_ROUTING`.
- Dependencies / risks / notes: requires `KVM_CAP_IRQ_ROUTING`; coverage is intentionally minimal and checks only page-boundary validation with fixed 4-byte end alignment; useful as a UAPI boundary test rather than a full routing-functional test.

## `sources/bpf-next/tools/testing/selftests/kvm/s390/keyop.c`
- Purpose: exercises s390 storage-key UAPIs: bulk get/set (`GET_SKEYS` / `SET_SKEYS`) and per-page `KVM_S390_KEYOP` operations (`RRBE`, `ISKE`, `SSKE`), including staged fault-in behavior.
- Key pieces: `_get_skeys()`, `set_skeys()`, and `do_keyop()` wrap the ioctls; `fault_in_buffer()` optionally faults each page into the vCPU at specific points; `test_init()`, `test_rrbe()`, `test_iske()`, and `test_sske()` compare actual vs expected key arrays across all pages and across multiple fault-in locations.
- Dependencies / risks / notes: depends on `KVM_CAP_S390_KEYOP`, `KVM_CAP_S390_UCONTROL`, and storage-key semantics such as the low bit always clearing; tests are host-side only and use a barebones VM, so correctness hinges on ioctl behavior, not guest execution; study the `expected[]` transformations, especially how `RRBE` should clear only the referenced bit.

## `sources/bpf-next/tools/testing/selftests/kvm/s390/memop.c`
- Purpose: broad s390 `KVM_S390_MEM_OP` coverage for logical, absolute, and SIDA accesses; read/write/cmpxchg; storage-key protection; override bits; injected exceptions; and generic error handling.
- Key pieces: `mop_desc` plus `ksmo_from_desc()` model the ioctl, and the `MOP`/`ERR_MOP`/`CHECK_N_DO` macros generate most calls; guest programs set up copy loops, storage keys, compare-exchange races, and protection scenarios; many tests contrast VM-scoped absolute ops with vCPU-scoped logical ops.
- Dependencies / risks / notes: depends on `KVM_CAP_S390_MEM_OP` and extension bits, sync-reg support, storage-key instructions, and raw control-register manipulation; this file is macro-heavy and stateful (`mem1`, `mem2`, stage sync), so following the test flow is easier if you start from `main()` and the named test helpers rather than from the macros; concurrency/cmpxchg sections are deterministic enough for selftest use but still the most brittle logic here.

## `sources/bpf-next/tools/testing/selftests/kvm/s390/resets.c`
- Purpose: verifies s390 normal, initial, and clear reset semantics against deliberately dirtied vCPU state and pending interrupts.
- Key pieces: `guest_code_initial()` dirties CRs, GPRs, FPRs, ACRs, then exits via `diag 0x501`; `inject_irq()` plants an emergency interrupt; `assert_normal()`, `assert_initial()`, and `assert_clear()` encode which state must be preserved or cleared for each reset type, using both sync-regs and explicit GET_* ioctls.
- Dependencies / risks / notes: depends on `KVM_CAP_S390_VCPU_RESETS` for normal/clear tests, on IRQ-state ioctls, and on exact register defaults such as `GBEA` and `PFAULT_TOKEN`; the main study value is the reset matrix: normal reset clears transient runtime state, initial reset restores architected initial state, and clear reset additionally zeroes general/access/floating/vector state.

## `sources/bpf-next/tools/testing/selftests/kvm/s390/shared_zeropage_test.c`
- Purpose: checks that executing a storage-key instruction in an s390 KVM process disables use of the host shared zeropage for that process.
- Key pieces: `maps_shared_zeropage()` uses `PAGEMAP_SCAN` with `PAGE_IS_PFNZERO`; the host faults in anonymous pages before and after VM execution; the guest does a single `sske` and exits via `GUEST_DONE`.
- Dependencies / risks / notes: depends on `/proc/self/pagemap`, `PAGEMAP_SCAN`, and the process-wide nature of shared-zeropage behavior; `madvise(..., MADV_NOHUGEPAGE)` is best-effort, and the test requires the kernel to expose PFN-zero scan info; integration-wise, it is testing a host MM subsystem side effect of running s390 guest storage-key instructions.

## `sources/bpf-next/tools/testing/selftests/kvm/s390/sync_regs_test.c`
- Purpose: validates `KVM_CAP_SYNC_REGS` on s390, including invalid bit rejection, readback fidelity, dirty-bit semantics, and optional `diag318` propagation.
- Key pieces: guest loops on `diag 0x501` while incrementing `r11`; `TEST_SYNC_FIELDS` selects `GPRS`, `ACRS`, `CRS`, and `DIAG318`; helpers compare `kvm_run->s.regs` against `KVM_GET_REGS` / `KVM_GET_SREGS` and test both accepted and invalid `kvm_valid_regs` / `kvm_dirty_regs` combinations.
- Dependencies / risks / notes: requires `KVM_CAP_SYNC_REGS`; exact SIE interception fields are asserted, so this is tightly tied to current exit behavior; study the distinction between `kvm_valid_regs` (what userspace wants refreshed) and `kvm_dirty_regs` (what userspace wants written back) because that is the entire contract under test.

## `sources/bpf-next/tools/testing/selftests/kvm/s390/tprot.c`
- Purpose: tests KVM emulation of the s390 `TEST PROTECTION` instruction under storage-key, fetch-protection, and override-bit scenarios.
- Key pieces: `tests[]` is the central scenario table; the guest sets storage keys, then runs stage-batched `tprot` checks via `perform_next_stage()`; the host uses `mprotect()` to force KVM emulation paths and updates CR0 fetch/storage-protection override bits through sync-regs.
- Dependencies / risks / notes: depends on page-0 mapping succeeding for some override scenarios, otherwise those cases are skipped; this is a coordinated host/guest test where page-table sharing is essential to trigger emulation; the best study path is to read `tests[]` as a declarative spec of expected permission outcomes.

## `sources/bpf-next/tools/testing/selftests/kvm/s390/ucontrol_test.c`
- Purpose: kselftest-harness coverage for s390 user-controlled VMs: privileged VM creation, UCAS map/unmap, direct `kvm_run`/SIE-block handling, storage-key intercept handling, FLIC attrs, and rejected APIs.
- Key pieces: the `uc_kvm` fixture creates `KVM_VM_S390_UCONTROL`, mmaps both `kvm_run` and the SIE page, and maps UCAS memory; `uc_handle_exit_*()` decodes `KVM_EXIT_S390_UCONTROL` and `KVM_EXIT_S390_SIEIC`; dedicated tests cover register sync, segment-translation remapping, skey instruction handling, FLIC device attrs, and GSI routing rejection.
- Dependencies / risks / notes: requires `CAP_SYS_ADMIN` and `KVM_CAP_S390_UCONTROL`; this file uses raw ioctls more than helper abstractions and is sensitive to exact SIE intercept encodings and ucontrol semantics; unlike most selftests, it exercises the low-level VM control surface directly, so it is a good reference for ucontrol API behavior.

## `sources/bpf-next/tools/testing/selftests/kvm/s390/user_operexec.c`
- Purpose: verifies opt-in forwarding of operation exceptions to userspace for instruction `0x0000` and a generic operation-exception opcode.
- Key pieces: tiny guest payloads emit `.word 0x0000` or `.word 0x0807`; tests enable `KVM_CAP_S390_USER_INSTR0` and/or `KVM_CAP_S390_USER_OPEREXEC` after vCPU creation and assert `KVM_EXIT_S390_SIEIC` with `ICPT_OPEREXC` and the expected `ipa`.
- Dependencies / risks / notes: requires at least `KVM_CAP_S390_USER_INSTR0`; coverage is intentionally narrow and focuses on enablement semantics plus exit reporting, not full recovery/injection flows; the combined test also shows `USER_OPEREXEC` is a superset for the zero instruction and that capability order is irrelevant.

## `sources/bpf-next/tools/testing/selftests/kvm/set_memory_region_test.c`
- Purpose: cross-arch memslot UAPI test suite; generic parts validate invalid flags and max slot count, while x86-specific parts stress moving/deleting in-use memslots, guest_memfd/private memory regions, and MMIO during exception vectoring.
- Key pieces: generic helpers probe `KVM_SET_USER_MEMORY_REGION` vs `_REGION2`, supported flag masks, and `KVM_CAP_NR_MEMSLOTS`; x86 code spins a guest on a mapped GPA, runs the vCPU in a thread, and mutates or deletes the backing memslot to force MMIO or shutdown/internal-error behavior; protected-VM tests validate `KVM_MEM_GUEST_MEMFD` binding rules and overlap rejection.
- Dependencies / risks / notes: heavily capability-gated (`KVM_CAP_GUEST_MEMFD`, `KVM_CAP_VM_TYPES`, `KVM_CAP_DISABLE_QUIRKS2`, etc.); move/delete tests are timing-sensitive and rely on sleeps/semaphores, so they are the most failure-prone pieces; for study, separate the generic memslot-validation half from the x86 race/protected-VM half.

## `sources/bpf-next/tools/testing/selftests/kvm/steal_time.c`
- Purpose: multi-architecture paravirtual stolen-time test that validates guest-visible steal time against host-induced preemption.
- Key pieces: each architecture supplies its own guest ABI plumbing (`MSR_KVM_STEAL_TIME`, SMCCC PV-time, SBI STA shared memory, or LoongArch device attrs) through `is_steal_time_supported()`, `steal_time_init()`, `check_steal_time_uapi()`, and arch-specific `guest_code()`; common code creates `NR_VCPUS`, runs a busy host thread pinned to the same CPU, and compares measured stolen time to `run_delay`.
- Dependencies / risks / notes: strongly scheduler/timing dependent and intentionally pins everything to CPU0 to force contention; UAPI checks focus on alignment/reserved-bit validation before the functional loop; the integration role is to verify both the setup interface and the monotonic accounting path under real preemption.

## `sources/bpf-next/tools/testing/selftests/kvm/system_counter_offset_test.c`
- Purpose: x86-only test for userspace adjustment of the guest-visible system counter through `KVM_VCPU_TSC_OFFSET`.
- Key pieces: `test_cases[]` covers zero and +/-180-second offsets; `setup_system_counter()` writes the vCPU device attr; the guest reads `rdtsc()`, and the host brackets each `KVM_RUN` with `host_read_guest_system_counter()` to assert the guest value fell within the expected interval.
- Dependencies / risks / notes: depends on `KVM_VCPU_TSC_CTRL/KVM_VCPU_TSC_OFFSET` device attrs and is unimplemented for other architectures; correctness is range-based because the counter is sampled concurrently on host and guest; it is effectively a UAPI visibility test for per-vCPU TSC offsetting.

## `sources/bpf-next/tools/testing/selftests/kvm/x86/amx_test.c`
- Purpose: validates AMX XTILE state handling in KVM: load/configure, save/restore across userspace exits and full VM recreation, `KVM_SET_XSAVE` restoration, and XFD-triggered `#NM`.
- Key pieces: raw AMX helpers (`__ldtilecfg`, `__tileloadd`, `__tilerelease`, `__xsavec`) and `check_xtile_info()` assert expected XTILE properties; guest sync flags (`TEST_SAVE_TILEDATA`, `TEST_COMPARE_TILEDATA`, `TEST_RESTORE_TILEDATA`, `TEST_SAVE_RESTORE`) drive host actions; the host snapshots full vCPU state with `vcpu_save_state()`, compares tile XSAVE payloads, restores XSAVE, and recreates the VM to verify persistence.
- Dependencies / risks / notes: requires AMX/XFD/XSAVE features plus permission enablement via `vm_xsave_require_permission(XFEATURE_MASK_XTILE_DATA)`; some checks hardcode exact XTILE offsets/sizes, so they are intentionally strict about current ABI expectations; this is both a guest-state test and a save/restore ABI test for KVM’s xstate handling.
