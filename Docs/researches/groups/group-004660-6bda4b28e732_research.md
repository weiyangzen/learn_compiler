## `sources/bpf-next/tools/testing/selftests/powerpc/math/mma.S`
Assembly smoke test for Matrix Multiply Assist: `test_mma` loads two 8-halfword vectors via `lxvh8x`, clears the accumulator with raw `xxsetaccz`, issues `xvi16ger2s`, extracts the accumulator with `xxmfacc`, and stores four 128-bit chunks to the output matrix. It depends on VSX/MMA ISA support and exact register/argument ABI; the raw `.long` opcodes are the main study risk because mnemonic meaning and toolchain validation are hidden.

## `sources/bpf-next/tools/testing/selftests/powerpc/math/mma.c`
C harness for the MMA smoke test: seeds two `uint16_t[8]` vectors, expects a 4x4 outer-product matrix in `z`, gates on `PPC_FEATURE2_ARCH_3_1` and `PPC_FEATURE2_MMA`, then calls `test_mma()`. Integration is through `test_harness()` and `utils.h`; risk is narrow coverage, since it validates only one operand pattern and one MMA opcode path.

## `sources/bpf-next/tools/testing/selftests/powerpc/math/vmx_asm.S`
Provides VMX state helpers: `check_vmx` compares saved vectors against non-volatile `v20-v31`, `test_vmx` loads VMX state, forks, and verifies preservation, and `preempt_vmx` loops checking state until a shared stop flag clears. It depends on `basic_asm.h`/`vmx_asm.h` macros, Altivec calling rules, and aligned stack save areas; the critical study point is that only non-volatile VMX registers are checked.

## `sources/bpf-next/tools/testing/selftests/powerpc/math/vmx_preempt.c`
Threaded stress test for VMX preservation across preemption: per-thread TLS `varray` is randomized, passed into `preempt_vmx()`, and many worker threads spin long enough to encourage context switches. Dependencies are pthreads, `utils.h`, and the assembly loop; risk is acknowledged in comments, since success is probabilistic and only failure is strong evidence.

## `sources/bpf-next/tools/testing/selftests/powerpc/math/vmx_signal.c`
Tests VMX signal-context save/restore by running `preempt_vmx()` workers and asynchronously sending `SIGUSR1`; the handler inspects `ucontext_t`/`mcontext_t` and compares `mc->v_regs->vrregs[20..31]` against TLS `varray`. It depends on Linux signal frame layout and Altivec context support; main risks are async-unsafe `printf()` in the handler and shared `bad_context` being process-global.

## `sources/bpf-next/tools/testing/selftests/powerpc/math/vmx_syscall.c`
Fork/syscall preservation test for VMX: `vmx_syscall()` repeatedly invokes assembly `test_vmx()` which loads VMX state, performs `fork`, and validates register persistence in parent/child. It integrates with the common harness and uses nested forks to increase scheduling noise; study risk is that failures are coarse `ret/child_ret` outcomes rather than detailed per-register diagnostics.

## `sources/bpf-next/tools/testing/selftests/powerpc/math/vsx_asm.S`
VSX analog of the VMX preemption helper: `check_vsx` stores live VSX state into the second half of the supplied array and calls C `vsx_memcmp()`, while `preempt_vsx` loads state, atomically decrements a startup counter, then loops checking until stopped. Dependencies are `load_vsx`/`store_vsx` from `vsx_asm.h` and the array-layout contract with C; key study note is that correctness relies on the buffer holding both expected and captured halves.

## `sources/bpf-next/tools/testing/selftests/powerpc/math/vsx_preempt.c`
Stress test for VSX preservation across preemption: TLS `varray[24]` uses the first 12 vectors as expected data and the second 12 as scratch for captured live VSX state, with `vsx_memcmp()` checking for zeroed/corrupted registers. It depends on `preempt_vsx()` and `PPC_FEATURE_HAS_VSX`; the notable risk is again probabilistic coverage, though the explicit zero-detection improves failure diagnosis.

## `sources/bpf-next/tools/testing/selftests/powerpc/mce/Makefile`
Minimal build glue for the machine-check test: builds `inject-ra-err`, includes shared `lib.mk`/`flags.mk`, and forces a dependency on `../harness.c`. Its integration role is just target registration; there is no per-target tuning beyond the standard selftests infrastructure.

## `sources/bpf-next/tools/testing/selftests/powerpc/mce/inject-ra-err.c`
Tests recovery from a VAS/NX real-address fault by opening `/dev/crypto/nx-gzip`, issuing `VAS_TX_WIN_OPEN`, mmaping the paste area, then deliberately storing through it and expecting `SIGBUS`; the handler advances `regs->nip` to skip the faulting store. Dependencies are `vas-api.h`, PowerPC `ucontext` register layout, and `utils.h`; risk is strong platform specificity and deliberate signal-frame mutation.

## `sources/bpf-next/tools/testing/selftests/powerpc/mce/vas-api.h`
Local UAPI fragment for VAS TX window setup: defines `VAS_TX_WIN_OPEN`, `VAS_TX_WIN_FLAG_QOS_CREDIT`, and `struct vas_tx_win_open_attr`. It is shared by the mce and nx-gzip tests; study focus is ABI shape and ioctl encoding, not behavior.

## `sources/bpf-next/tools/testing/selftests/powerpc/mm/Makefile`
Registers the MM selftests, extended tests, generated temp file, special `-m64` flags for 64-bit-only cases, `-fno-stack-protector` for the load/store stack expansion test, and pthread linkage for a few targets. It integrates a wide spread of binaries into the common harness; important configuration risk is that per-target flags materially affect the exercised code paths.

## `sources/bpf-next/tools/testing/selftests/powerpc/mm/bad_accesses.c`
Walks many synthetic invalid addresses and verifies fault classification: `bad_access()` traps `SIGSEGV` via `sigsetjmp`, records `si_code`/`si_addr`, and accepts only `SEGV_MAPERR` in valid kernel-virtual ranges or `SEGV_BNDERR` otherwise. It depends on `using_hash_mmu()` and page-size/MMU mode to derive `kernel_virt_end`; main study note is that the address-generation logic is architecture-policy aware rather than generic bounds checking.

## `sources/bpf-next/tools/testing/selftests/powerpc/mm/exec_prot.c`
Tests execute-only and non-executable mappings using plain `mprotect`: it builds a page of PPC instructions (`TRAP`, NOPs, `BLR`), installs `SIGSEGV`/`SIGTRAP` handlers, then verifies read/write/execute faults and successes across permission combinations. Dependencies are `pkeys.h` for optional `SEGV_PKUERR` acceptance and Radix capability checks; risk is heavy reliance on signal-driven permission restoration and GNU semantics where `PROT_EXEC` implies readable code pages.

## `sources/bpf-next/tools/testing/selftests/powerpc/mm/hugetlb_vs_thp_test.c`
Regression loop for hugepage-vs-THP interactions: it optionally maps a fixed 16MB hugetlb region, unmaps it, maps normal anonymous memory at the same address, touches it, and repeats 10,000 times. Integration is simple harness execution; the study value is in reproducing a kernel hang/softlockup class rather than checking rich invariants.

## `sources/bpf-next/tools/testing/selftests/powerpc/mm/large_vm_fork_separation.c`
Validates copy-on-write separation for mappings above 512TB on 64K-page kernels: parent maps at `512ul << 40`, writes `1`, forks, child writes its PID, and pipes synchronize a parent re-read to ensure the child’s write is not visible. Dependencies are `MAP_FIXED_NOREPLACE`, 64K pages, and large-address-space kernel support; main risk is environment sensitivity if the kernel lacks 4TB/extended-id support.

## `sources/bpf-next/tools/testing/selftests/powerpc/mm/large_vm_gpr_corruption.c`
Targets a specific hash-MMU large-address bug that could corrupt `r9-r13` during SLB faults while saving PPR: it creates 64 sparse 1PB-region mappings, touches them in inline asm while snapshotting/restoring GPRs, and repeatedly forks until a timeout. Dependencies are hash MMU, 64K pages, and precise inline-asm constraints; study note is that this is a directed regression for a documented kernel bug, not a general VM test.

## `sources/bpf-next/tools/testing/selftests/powerpc/mm/pkey_exec_prot.c`
Comprehensive execute-protection test using PowerPC memory protection keys: it allocates exec-only pkeys, exercises read/write/execute against a code page, and uses `SIGSEGV` to distinguish `SEGV_ACCERR` from `SEGV_PKUERR` while restoring AMR/IAMR-derived permissions. Dependencies are `pkeys.h` syscalls/helpers and signal metadata extraction; risk lies in subtle multi-fault sequences, especially for write attempts that can trigger both pkey and access faults.

## `sources/bpf-next/tools/testing/selftests/powerpc/mm/pkey_siginfo.c`
Races two threads repeatedly reassigning the same page between a permissive and restrictive pkey, then checks the faulting `siginfo` reports the restrictive key, not whichever update “won” elsewhere. Important symbols are `perm_pkey`, `rest_pkey`, `rights`, `fault_addr`, and the barrier-synchronized `protect()`/`protect_access()` pair; study focus is on kernel fault attribution under concurrent `pkey_mprotect()` churn.

## `sources/bpf-next/tools/testing/selftests/powerpc/mm/prot_sao.c`
Simple availability test for `PROT_SAO`: if the CPU is ISA 2.06, not ISA 3.1, and not a guest/LPAR by the chosen probe, it mmaps a 64K anonymous region with `PROT_SAO` and writes to it. Integration is minimal; the main limitation is that it only checks acceptance, not memory-ordering semantics.

## `sources/bpf-next/tools/testing/selftests/powerpc/mm/segv_errors.c`
Verifies that accesses to a mapped but permissionless page fault with `SEGV_ACCERR`: the handler marks `faulted`, captures `si_code`, and increments `regs->nip` so execution continues after the faulting load/store. It depends on PowerPC `ucontext` layout and `mb()` barriers from `utils.h`; risk is architecture specificity of skipping exactly one instruction.

## `sources/bpf-next/tools/testing/selftests/powerpc/mm/stack_expansion_ldst.c`
Recursively consumes stack to a chosen depth, then performs a load or store at a computed address near the stack top to test whether hardware access expands the stack or SIGSEGVs past `RLIMIT_STACK`. Key pieces are `consume_stack()`, `/proc/self/maps` parsing for `[stack]`, and per-case child isolation; the study note is that this intentionally disables stack protector and uses recursion shape to force real stack growth behavior.

## `sources/bpf-next/tools/testing/selftests/powerpc/mm/stack_expansion_signal.c`
Tests whether signal delivery itself can expand the stack without faulting: child recurses to a configurable depth, notifies the parent, then waits for `SIGUSR1` and reports success. Dependencies are `../pmu/lib.h` pipe helpers and the stack-base alignment heuristic; risk is that it validates one delivery style (`SIGUSR1` to a stopped recursion) rather than all signal-stack edge cases.

## `sources/bpf-next/tools/testing/selftests/powerpc/mm/stress_code_patching.sh`
Shell stress harness for a kernel code-patching/ftrace regression: toggles `current_tracer` between `function` and `nop` for 30 seconds, clearing/checking `dmesg` for `ftrace bug` and preexisting “FUNCTION TRACING IS CORRUPTED”. It depends on mounted `debugfs`, tracing files, and `dmesg`; study note is that exit code `4` is used for selftest skip semantics.

## `sources/bpf-next/tools/testing/selftests/powerpc/mm/subpage_prot.c`
Exercises the `subpage_prot` syscall on 64K pages by marking selected 4K subpages read-only or inaccessible, then performing inline-asm loads/stores and checking faults via `dar` and a `SIGSEGV` handler that advances `nip`. It depends on PowerPC-only syscall support, exact subpage bit encoding in the `map[]`, and a generated temp file for file-backed tests; the main risk is intimate coupling to low-level fault reporting and page-size assumptions.

## `sources/bpf-next/tools/testing/selftests/powerpc/mm/tlbie_test.c`
Large concurrency stress test for a TLB invalidation/context-switch race: “rim” threads repeatedly flush/load/compare/store patterned words in disjoint chunks while a snapshot thread flips one alias read-only, copies through another alias, and checks for stores after protection changes. Important symbols are the store-pattern encoding (`THREAD_ID_BITS`, `WORD_OFFSET_BITS`, `SWEEP_ID_BITS`), shared-memory dual mappings `map1/map2`, and per-thread log files; study note is that this is a purpose-built reproducer with extensive anomaly logging rather than a simple pass/fail unit test.

## `sources/bpf-next/tools/testing/selftests/powerpc/mm/wild_bctr.c`
Validates register preservation and signal context when branching via CTR to an invalid address: it poisons GPRs 15–29, calls a bad function pointer (`BAD_NIP`/AIX descriptor variant), captures `pt_regs` in `SIGSEGV` or `SIGUSR2`, and confirms `nip` plus poisoned registers survive. Dependencies are PowerPC signal frames, optional `_CALL_AIXDESC`, and inline asm register setup; key risk is reliance on exact branch-fault and signal-save semantics.

## `sources/bpf-next/tools/testing/selftests/powerpc/nx-gzip/Makefile`
Builds two generated NX gzip sample binaries plus a shell test, with `-O3 -m64` and local include paths into `include/` and `../include/`, and reuses `gzip_vas.c`/`../utils.c` for both binaries. The configuration is important because these samples are ABI- and alignment-sensitive.

## `sources/bpf-next/tools/testing/selftests/powerpc/nx-gzip/gunz_test.c`
User-space sample decompressor for the NX gzip accelerator: it parses gzip headers manually, manages ring-buffered input/output FIFOs, builds direct/indirect DDE lists, resumes partial decompression using history/SFBT/SUBC metadata, and validates trailer CRC/ISIZE. Dependencies are `nxu.h`, `nx.h`, `crb.h`, the VAS handle from `gzip_vas.c`, and SIGSEGV fault handling; study risk is high complexity in resume/state-machine logic, especially around partial completion and page-fault retry paths.

## `sources/bpf-next/tools/testing/selftests/powerpc/nx-gzip/gzfht_test.c`
Sample compressor that emits fixed-Huffman gzip streams using NX: it reads a whole file, writes a blank gzip header, compresses in chunks with `compress_fht_sample()`, appends sync-flush blocks between chunks, sets the final bit on the last block, and appends CRC/ISIZE. Dependencies are `nxu.h`, `nx.h`, `utils.h`, sysfs `req_max_processed_len`, and VAS initialization; main study note is that it is deliberately simple and not a general-purpose compressor.

## `sources/bpf-next/tools/testing/selftests/powerpc/nx-gzip/gzip_vas.c`
Shared runtime for submitting NX gzip jobs over VAS: `nx_function_begin/end()` open `/dev/crypto/nx-gzip`, issue `VAS_TX_WIN_OPEN`, map the paste area, and `nxu_submit_job()` performs `copy`/`paste`, waits for CSB validity, and cooperates with SIGSEGV-driven page-fault recovery. Important symbols are `struct nx_handle`, `nx_wait_for_csb()`, `nx_fault_storage_address`, and `nxu_touch_pages()`; risks are manual polling, signal-global fault state, and tricky lifetime handling around mapped paste windows.

## `sources/bpf-next/tools/testing/selftests/powerpc/nx-gzip/include/copy-paste.h`
Defines raw PowerPC VAS `copy`/`paste` instruction encodings and inline wrappers `vas_copy()`/`vas_paste()` that return CR0 status. It is ABI/tooling critical because the accelerator interface is expressed through literal opcodes rather than kernel syscalls.

## `sources/bpf-next/tools/testing/selftests/powerpc/nx-gzip/include/crb.h`
Documents and defines the generic coprocessor request/status/completion/data-descriptor block layouts and bit masks used by NX jobs. Its integration role is structural ABI description for hardware command blocks; study focus is field size/alignment and endian interpretation rather than executable logic.

## `sources/bpf-next/tools/testing/selftests/powerpc/nx-gzip/include/nx.h`
Small public-facing API header for NX functions: names `NX_FUNC_COMP_842`/`NX_FUNC_COMP_GZIP`, defines `struct nx842_func_args` and `struct nxbuf_t`, and declares `nx_function_begin/function/end`. It is a thin abstraction layer; behavior is implemented elsewhere.

## `sources/bpf-next/tools/testing/selftests/powerpc/nx-gzip/include/nx_dbg.h`
Debug/logging support for NX gzip code: declares global tracing flags, a global `pthread_mutex_t mutex_log`, and macros `prt_*`, `hw_trace`, `sw_trace` that serialize writes to `nx_gzip_log`. Study note: the header defines a non-`extern` mutex, so include discipline matters to avoid multiple-definition problems if compiled into multiple translation units.

## `sources/bpf-next/tools/testing/selftests/powerpc/nx-gzip/include/nxu.h`
Core NX gzip hardware ABI and helper macro header: defines DDE/CRB/CPB/CSB layouts, endian-safe `get*/put*` field accessors, completion-code enums, gzip function codes, and prototypes for `nxu_submit_job()`/`nxu_touch_pages()`. This is the most important binary-tooling surface in the NX subset; risks are endian/alignment mistakes and semantic misuse of resume-related fields like `histlen`, `subc`, `sfbt`, and DHT buffers.

## `sources/bpf-next/tools/testing/selftests/powerpc/nx-gzip/include/vas-api.h`
Duplicate local VAS UAPI header for the nx-gzip subtree, matching the mce version. Integration role is stable ioctl ABI for VAS window creation.

## `sources/bpf-next/tools/testing/selftests/powerpc/nx-gzip/nx-gzip-test.sh`
End-to-end functional script for the NX gzip samples: checks `/dev/crypto/nx-gzip` writability, generates random files of multiple sizes, compresses with `gzfht_test`, decompresses with `gunz_test`, and repeats in 16 parallel jobs. Dependencies are the built binaries and kernel/device support; study note is that it validates pipeline interoperability, not byte-for-byte output comparison against a reference implementation.

## `sources/bpf-next/tools/testing/selftests/powerpc/papr_attributes/Makefile`
Registers `attr_test` and pulls in shared selftest build flags plus `../harness.c`/`../utils.c`. It is straightforward build integration.

## `sources/bpf-next/tools/testing/selftests/powerpc/papr_attributes/attr_test.c`
Sniff test for `/sys/firmware/papr/energy_scale_info`: enumerates numeric subdirectories, classifies expected IDs with `value_type()`, and ensures `desc`, `value`, and where applicable `value_desc` exist and are non-empty. Dependencies are sysfs layout and `utils.h`; risk is intentionally shallow validation, since it checks presence/content but not semantic correctness of attribute values.

## `sources/bpf-next/tools/testing/selftests/powerpc/papr_sysparm/Makefile`
Builds `papr_sysparm`, adds `$(KHDR_INCLUDES)` for kernel UAPI headers, and uses the common harness/util sources. Configuration matters because the test includes `<asm/papr-sysparm.h>` directly.

## `sources/bpf-next/tools/testing/selftests/powerpc/papr_sysparm/papr_sysparm.c`
Device-interface test suite for `/dev/papr-sysparm`: covers open/close, a known valid GET (`parameter = 20`), known-invalid GET (`UINT32_MAX` expecting `EOPNOTSUPP`), bad-pointer `EFAULT`, non-settable `EPERM`, and read-only-fd `EBADF`. Important structure is `struct sysparm_test sysparm_tests[]`; study note is that the suite is ABI/error-contract oriented, not firmware-data-content oriented.

## `sources/bpf-next/tools/testing/selftests/powerpc/papr_vpd/Makefile`
Builds `papr_vpd`, adds kernel-header includes, and reuses common harness/util sources. No special flags beyond UAPI access.

## `sources/bpf-next/tools/testing/selftests/powerpc/papr_vpd/papr_vpd.c`
Exercises `/dev/papr-vpd` handle creation and read semantics: it checks open/close, EINVAL for unterminated location codes, EFAULT for null handles, “all VPD” retrieval, rereads, byte-at-a-time reads, early close, and a derived system location code from device tree files. Dependencies are `<asm/papr-vpd.h>`, sysfs/device-tree conventions, and `read_file_alloc()`; study note is that content validation is light, using `"System VPD"` as a heuristic marker.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/Makefile`
Top-level PMU build orchestrator: builds core binaries plus subdirectories `ebb`, `sampling_tests`, and `event_code_tests`, wires extra shared sources (`event.c`, `lib.c`, `utils.c`, `harness.c`), forces `count_*` loop tests to `-m64`, and overrides run/install/clean recursion. Its integration role is significant because many PMU tests rely on shared helpers and out-of-tree sub-builds.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/branch_loops.S`
Defines `indirect_branch_loop`, a tight GOT-based `mtctr`/`bctr` loop with `ITER_SHIFT` determining iteration count. It is a low-level workload generator for branch/PMU studies; dependency is PPC ELF/GOT code generation.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/count_instructions.c`
Counts instructions around an assembly 32-instruction loop using perf events for instructions and cycles, calibrates null-loop overhead, then checks measured counts stay within a 0.0001% tolerance. Dependencies are `event.h`, `lib.h`, `utils.h`, `prctl(PR_TASK_PERF_EVENTS_*)`, and `thirty_two_instruction_loop`; study note is that correctness hinges on the loop body really remaining 32 instructions.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/count_stcx_fail.c`
Similar calibration-based perf test, but also counts raw `PM_STCX_FAIL` events while running a loop with LL/SC pairs and adjusts expected instructions by `10 * stcx_fail_count`. Dependencies match `count_instructions.c` plus the raw event encoding and `thirty_two_instruction_loop_with_ll_sc`; risk is the hard-coded “10 instructions per fail” model.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/Makefile`
Builds the EBB test suite, forces 64-bit and disables PIE when supported because the assembly EBB handler expects fixed ABI semantics, and links all tests against `ebb.c`, `ebb_handler.S`, tracing, busy-loop, shared PMU/event/lib sources. The no-PIE logic is a crucial build constraint here.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/back_to_back_ebbs_test.c`
Tests nested/back-to-back EBB delivery by using a very small `sample_period` so PMC1 overflows again while still inside the EBB handler; after `NUMBER_OF_EBBS`, the handler leaves counters frozen to break the loop. Integration is through `ebb.c` helpers and trace logging; study note is that the test explicitly exercises handler-exit reentry semantics.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/busy_loop.S`
A hand-written workload that saves/restores many GPRs, spins briefly, verifies register integrity, trashes registers, reloads saved values, and returns success/failure. It is the common “do work while checking userspace register preservation” primitive for many EBB tests.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/close_clears_pmcc_test.c`
Verifies that closing an EBB event removes PMU userspace access: after taking at least one EBB, it closes the event and expects `catch_sigill(write_pmc1)` to succeed, while reads of EBB-specific registers remain allowed. Dependencies are `ebb.c` state setup and `SIGILL` trapping; study focus is PMCC cleanup semantics.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/cpu_event_pinned_vs_ebb_test.c`
Conflict test where a pinned CPU event is installed before a child tries to enable EBB; expected outcome is that the child fails its EBB enable/read path and exits with code `2`. Dependencies are CPU binding, interprocess pipe sync, and `event_open_with_cpu`; the study point is perf scheduler exclusivity arbitration.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/cpu_event_vs_ebb_test.c`
Non-pinned variant of the previous conflict: a CPU event is active, but the child’s exclusive EBB should be able to force it off the PMU and run successfully. It uses the same pipe choreography; validation is weaker because the CPU event “may have run” and only the child’s success is required.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/cycles_test.c`
Basic EBB smoke test: counts user cycles on PMC1, enables a standard EBB handler, spins until 10 EBBs arrive, and checks aggregate PMC count against `ebb_count * sample_period` with tolerance. It is the canonical reference case for the EBB helper stack.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/cycles_with_freeze_test.c`
Tests interaction between EBB overflows and manual `MMCR0_FC` freezing by toggling `counters_frozen` around the busy loop and using a custom handler that preserves `FC` when overflow happens during the frozen window. Important signals are `fc_cleared` and `ebbs_while_frozen`; study note is that it probes a subtle hardware/software race on freeze-bit ownership.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/cycles_with_mmcr2_test.c`
Checks that user-accessible `MMCR2` bits survive EBB activity: alternates between two expected values, runs busy loops until enough EBBs occur, and flags any unexpected readback. Dependencies are PMC1 cycle counting and direct SPR access; the main risk is limited coverage to two handcrafted `MMCR2` patterns.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/ebb.c`
Core EBB support library: owns global `ebb_state`, sample-period accounting, handler setup (`setup_ebb_handler`), EBB reset flows, PMU freeze/unfreeze, PMC read/write helpers, child-process test scaffolding, SIGILL trapping, and human-readable state dumps. This file is the central integration layer for the whole EBB suite; study focus should be on the reset sequence (`MMCR0`/`BESCR`), count accumulation logic, and how child tests distinguish expected enable failures.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/ebb.h`
Public interface for EBB tests: declares `struct ebb_state`, PMC/sample helpers, global `sample_period`, and all lifecycle/helper functions used across the EBB suite. It also defines the in-memory contract for stats and trace storage, making it a key coordination header.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/ebb_handler.S`
Full userspace EBB exception handler in assembly: saves all GPRs, SPR state, and 64 VSRs to a large stack frame, restores TOC, calls `ebb_hook`, then restores everything and returns with raw `RFEBB`. Dependencies are ELFv1/ELFv2 ABI differences, `reg.h`, and exact register-save layout; this is the most ABI-sensitive file in the EBB subset and the best study target for understanding handler correctness.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/ebb_on_child_test.c`
Shows that a parent can create/enable an EBB event for a child that does not enable EBB delivery itself; the child merely proves PMU access remains possible by writing PMC1 and exits cleanly without taking EBBs. The role is a minimal cross-process ownership test.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/ebb_on_willing_child_test.c`
Companion test where the child prepares its own handler and enables global EBB delivery before the parent opens the event on its behalf, then spins until it receives EBBs. This validates cross-process event ownership plus child-side handler execution.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/ebb_vs_cpu_event_test.c`
Conflict test in the opposite order from `cpu_event_vs_ebb`: the child installs EBB first, then the parent tries to add a CPU event on the same bound CPU; expectation is that the EBB keeps priority and the CPU event does not fully run. The main metric is `enabled > running` for the CPU event.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/event_attributes_test.c`
Negative/positive API test for perf EBB event attributes: it verifies required PMC selection, exclusivity, no `freq`, no `sample_period`, no `enable_on_exec`, no `inherit`, group-consistency of the EBB bit, and task-only usage. It is valuable as an encoded spec for what the kernel perf EBB interface is supposed to reject.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/fork_cleanup_test.c`
Checks that `fork()` clears EBB/PMU state in the child: the child expects zeroed `BESCR`/`EBBHR`/`EBBRR`, `SIGILL` on `write_pmc1`, but still allows `event_read()` on the inherited fd. This is a lifecycle/regression test for PMU context sanitization across fork.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/instruction_count_test.c`
EBB-based instruction-count validation: counts `PM_RUN_INST_CMPL` on PMC4 using EBB overflows instead of plain perf reads, calibrates overhead, toggles `MMCR0_FC` around the instruction loop, and checks counts across several magnitudes. Dependencies are the custom `pmc4_ebb_callee()` and the common 32-instruction loop; study note is that it bridges raw PMC overflow accounting with higher-level perf expectations.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/lost_exception_test.c`
Attempts to reproduce a hardware/kernel race where an EBB is lost across context switch (`CPU_FTR_PMAO_BUG`): it uses a small sample period, repeatedly calls `sched_yield()`, and slightly perturbs the period to move the overflow point around. It is effectively a long-running stress reproducer with timeout-based failure semantics.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/multi_counter_test.c`
Runs six grouped EBB events simultaneously, enables all six PMCs in the handler, and spins until multiple overflows occur. Integration uses group `PERF_EVENT_IOC_ENABLE`; the test’s main role is validating multi-counter save/restore and grouped EBB scheduling.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/multi_ebb_procs_test.c`
Starts four child processes all running the basic cycle-count EBB test on one CPU for 10 seconds, then signals them to stop and checks they all survived. The study note is that it stresses PMU context switching across multiple EBB-enabled processes rather than event arithmetic.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/no_handler_test.c`
Verifies sane behavior with an enabled EBB event but `EBBHR == 0`: after overflow, it expects PMU freeze and `PMAO` set in `MMCR0`, with no jump to address zero. It is a narrow but important safety test for missing-handler cases.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/pmae_handling_test.c`
Tests that PMAE handling survives context switches even when the task yields inside the EBB handler with PMAE clear; the custom handler compares `MMCR0` before and after `sched_yield()`. This is a scheduler/PMU-state interaction test targeting restoration of precise PMU enable bits.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/pmc56_overflow_test.c`
Confirms unused PMC5/PMC6 stay frozen when the active EBB event is on PMC2 and kernel `FC56` logic should suppress stray counting: the handler checks whether PMC5/6 reached overflow and counts that as failure. It is a focused regression on secondary-counter gating.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/reg_access_test.c`
Simple direct-SPR access test showing userspace can read/write `BESCR` and `EBBHR` when EBB is supported. Its integration role is basic capability probing before more complex EBB flows.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/regs_access_pmccext_test.c`
Post-close access-control test for ISA 3.1 group-B PMU registers: after a normal EBB run and event close, it expects `dump_ebb_state()` to SIGILL on CPUs with `PMCCEXT` semantics, otherwise it just dumps state. This complements `close_clears_pmcc_test` with newer ISA behavior.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/task_event_pinned_vs_ebb_test.c`
Per-task pinned event conflict test: a pinned task event is attached to the child before the child attempts EBB setup, so the EBB path should fail and return exit code `2`. Dependencies are per-task perf events and the shared `ebb_child()` protocol.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/task_event_vs_ebb_test.c`
Non-pinned per-task conflict variant: a regular task event is attached to the child, then the child enables EBB and should succeed, implying the EBB can displace the task event. Validation is intentionally light because the displaced task event may or may not accumulate useful counts.
