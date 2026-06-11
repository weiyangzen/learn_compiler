## `sources/bpf-next/tools/testing/selftests/arm64/mte/check_mmap_options.c`
- Purpose/role: exhaustive arm64 MTE selftest for `mmap`/`mprotect`-based anonymous and file mappings, validating overflow/underflow tag faults, optional address-tag exposure, store-only mode, and behavior when trying to clear `PROT_MTE`.
- Key symbols/deps/risks: `check_mte_memory()` is the core fault oracle; `check_anonymous_memory_mapping()`, `check_file_memory_mapping()`, and `check_clear_prot_mte_flag()` drive allocation variants via `mte_common_util.*`; `test_cases[]` is the matrix. Risks are heavy dependence on global signal/fault state and very large scenario count, which can hide failures behind setup/skip logic rather than per-case isolation.

## `sources/bpf-next/tools/testing/selftests/arm64/mte/check_prctl.c`
- Purpose/role: validates user ABI for `PR_SET_TAGGED_ADDR_CTRL`/`PR_GET_TAGGED_ADDR_CTRL` across basic MTE modes and optional store-only support.
- Key symbols/deps/risks: `set_mode_test()` gates expectations with `AT_HWCAP2`/`AT_HWCAP3`; `mte_modes[]` is the supported mask table. Integration is purely prctl/auxv-based with `kselftest.h`; study note is that this checks control-plane state only, not memory accesses.

## `sources/bpf-next/tools/testing/selftests/arm64/mte/check_tags_inclusion.c`
- Purpose/role: tests MTE tag inclusion masks by repeatedly generating tagged pointers and verifying excluded/included tag behavior plus access validity.
- Key symbols/deps/risks: `verify_mte_pointer_validity()` checks in-range success and out-of-range failure; `check_single_included_tags()`, `check_multiple_included_tags()`, `check_all_included_tags()`, `check_none_included_tags()` vary inclusion masks via `mte_switch_mode()`. Risk: semantics are subtle because `MT_INCLUDE_VALID_TAG(tag)` excludes `tag`, so the test is about forbidden-tag avoidance despite some function names sounding like “included”.

## `sources/bpf-next/tools/testing/selftests/arm64/mte/check_user_mem.c`
- Purpose/role: exercises kernel access to tagged user buffers through `read`, `write`, `readv`, and `writev`, comparing sync vs async MTE behavior when part of a buffer is retagged incompatibly.
- Key symbols/deps/risks: `check_usermem_access_fault()` is the main scenario driver; it maps/tag-modifies a 2-page buffer and iterates offsets and sizes. Visible risks: `tag_offsets[]` is initialized before `page_sz = getpagesize()`, so one configured offset starts as zero, and sync-mode success uses `syscall_len < len` instead of `< size`, which looks easy to misread or misuse.

## `sources/bpf-next/tools/testing/selftests/arm64/mte/mte_common_util.c`
- Purpose/role: shared MTE test runtime for signal handling, tagged memory allocation/free, tag manipulation, mode switching, and environment save/restore.
- Key symbols/deps/risks: global state lives in `cur_mte_cxt`, `mtefar_support`, `mtestonly_support`; `mte_default_handler()` validates `SEGV_MTESERR`/`SEGV_MTEAERR` against a prepared trigger window; allocators wrap `mmap`, `mprotect`, file setup, and assembly helpers from `mte_helper.S`. Risk: `create_temp_file()` returns `0` on failure while many callers test for `-1`, a visible API mismatch.

## `sources/bpf-next/tools/testing/selftests/arm64/mte/mte_common_util.h`
- Purpose/role: public interface for the MTE helpers plus small inline test-framework adapters for pass/fail/skip handling and allocation validation.
- Key symbols/deps/risks: defines `enum mte_mem_type`, `enum mte_mode`, `struct mte_fault_cxt`, and prototypes for allocation/tag/signal/setup helpers and assembly entry points. Study note: `evaluate_test()`, `check_allocated_memory()`, and `check_allocated_memory_range()` encode common kselftest result policy and are central to how callers treat setup failures.

## `sources/bpf-next/tools/testing/selftests/arm64/mte/mte_def.h`
- Purpose/role: local ABI and bitfield definitions for MTE selftests, decoupled from potentially older kernel/uapi headers.
- Key symbols/deps/risks: defines fallback constants for `SEGV_MTE*`, `PROT_MTE`, `HWCAP2_MTE`, prctl bit shifts, and all tag/address-tag manipulation macros such as `MT_FETCH_TAG()`, `MT_SET_ATAG()`, `MT_INCLUDE_VALID_TAG()`. Integration role is purely compile-time; study note is that these macros drive both C helpers and `mte_helper.S`.

## `sources/bpf-next/tools/testing/selftests/arm64/mte/mte_helper.S`
- Purpose/role: arm64 MTE assembly primitives for inserting tags, storing/clearing allocation tags over a range, and manipulating `PSTATE.TCO`.
- Key symbols/deps/risks: uses `irg`, `gmi`, `ldg`, `stg`, `stzg`, `msr tco`, `mrs tco`; C code calls these via `mte_common_util.h`. Risk/study note: these routines assume aligned ranges and active CPU support, so higher-level validation must reject unaligned pointers first.

## `sources/bpf-next/tools/testing/selftests/arm64/pauth/Makefile`
- Purpose/role: build logic for pointer-authentication selftests, with compiler-feature probing and per-target architecture selection.
- Key symbols/deps/risks: probes GCC support for `-march=armv8.3-a` and `-mbranch-protection=pac-ret`; builds `pac`, `exec_target`, `pac_corruptor.o`, and `helper.o`; deliberately targets `armv8.2-a` for final binaries to avoid mandatory PAC instruction emission in ordinary code paths. Study note: this Makefile is ABI-sensitive and part of test validity, not just build plumbing.

## `sources/bpf-next/tools/testing/selftests/arm64/pauth/exec_target.c`
- Purpose/role: tiny worker process used by `pac.c` to sign one value after `exec()`, so tests can compare PAC keys across exec boundaries.
- Key symbols/deps/risks: reads a `size_t` from stdin, uses `getauxval(AT_HWCAP)` to gate `HWCAP_PACA`/`HWCAP_PACG`, writes a filled `struct signatures` to stdout. Integration role is intentional process separation; study note is that it keeps worker logic minimal so `exec()` semantics, not extra code, dominate.

## `sources/bpf-next/tools/testing/selftests/arm64/pauth/helper.c`
- Purpose/role: inline-assembly wrappers around PAC signing instructions for instruction/data/generic keys.
- Key symbols/deps/risks: `keyia_sign()`, `keyib_sign()`, `keyda_sign()`, `keydb_sign()` use `paciz*`/`pacdz*`; `keyg_sign()` uses `pacga`. These are leaf helpers used across tests and directly expose architectural instruction behavior.

## `sources/bpf-next/tools/testing/selftests/arm64/pauth/helper.h`
- Purpose/role: shared declarations for PAUTH helpers and the `struct signatures` exchange format.
- Key symbols/deps/risks: `NKEYS`, `struct signatures`, `pac_corruptor()`, and all `key*sign()` prototypes. Integration note: layout of `struct signatures` must stay consistent between `pac.c` and `exec_target.c`.

## `sources/bpf-next/tools/testing/selftests/arm64/pauth/pac.c`
- Purpose/role: main PAUTH test harness covering corrupt PAC faulting, instruction-effect checks, key distinctness, key changes across `exec()`, and preservation across context switches.
- Key symbols/deps/risks: uses `TEST()`/`TEST_HARNESS_MAIN`, signal-based recovery via `sigsetjmp`, helper routines `sign_specific()`, `sign_all()`, `exec_sign_all()`, `n_same()`, `n_same_single_set()`. Visible risk: `n_same_single_set()` writes `vals[4]` when `nkeys >= 4`, which overruns the VLA when `nkeys == 4`.

## `sources/bpf-next/tools/testing/selftests/arm64/pauth/pac_corruptor.S`
- Purpose/role: minimal assembly reproducer that signs LR with `paciasp`, flips one PAC bit, then authenticates/returns to force failure.
- Key symbols/deps/risks: `eor lr, lr, #1 << 53` is the deliberate corruption; called by `pac.c` to validate SIGSEGV/SIGILL delivery. Study note: the test depends on top-byte-ignore assumptions described in comments.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/Makefile`
- Purpose/role: generic build driver for arm64 signal selftests, auto-discovering per-testcase binaries and linking each one with shared framework sources.
- Key symbols/deps/risks: `SRCS := $(filter-out testcases/testcases.c,...)`, `COMMON_SOURCES`, `COMMON_HEADERS`, and a secondary-expansion pattern rule compile each binary from `<test>.c` plus the framework. Integration role is important: every testcase is a standalone executable linked against the same wrapper/runtime.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/signals.S`
- Purpose/role: assembly helper implementing `fake_sigreturn()`, which crafts a user-controlled signal frame on the stack and invokes `rt_sigreturn`.
- Key symbols/deps/risks: copies an input frame with `memcpy`, stores the synthetic SP into `current->token` as a marker, optionally misaligns SP, then executes `svc #__NR_rt_sigreturn`. This is core ABI tooling for sigframe-validation tests; risk is intentional undefined/hostile control flow if kernel validation misses something.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/sve_helpers.c`
- Purpose/role: enumerates supported SVE/SME vector lengths by probing `prctl(PR_*_SET_VL)`.
- Key symbols/deps/risks: global `vls[]` and `nvls`; `sve_fill_vls()` handles SVE vs SME differences and explicitly copes with non-consecutive SME VLs. Integration role is shared setup for multiple VL-sensitive testcases.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/sve_helpers.h`
- Purpose/role: declarations for VL enumeration plus a small register accessor for `SVCR`.
- Key symbols/deps/risks: `VLS_USE_SVE`, `VLS_USE_SME`, externs for `vls[]`/`nvls`, `sve_fill_vls()`, and `get_svcr()`. Study note: this header bridges C tests to architectural state without depending on libc wrappers.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/test_signals.c`
- Purpose/role: generic per-test wrapper that binds a testcase descriptor `tde` to common setup/init/run/cleanup/result flow.
- Key symbols/deps/risks: global `current = &tde`; `main()` optionally enables GCS, logs descriptor metadata, runs `test_setup()/test_init()/test_run()/test_cleanup()/test_result()`, then `exit()`s instead of returning. Integration role is central: every signal testcase enters through this file.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/test_signals.h`
- Purpose/role: defines the `tdescr` contract and feature flags used by the signal selftest framework.
- Key symbols/deps/risks: feature bits (`FEAT_SVE`, `FEAT_SME`, `FEAT_GCS`, etc.), `get_regval` macro, and large `struct tdescr` covering required/incompatible features, expected signals, lifecycle hooks, saved/live contexts, and result state. Study note: the first `token` field is intentionally ABI-visible to `signals.S`.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/test_signals_utils.c`
- Purpose/role: shared runtime for signal tests: installs handlers, checks feature availability, routes expected signals, copies `ucontext_t`, and finalizes results.
- Key symbols/deps/risks: `default_handler()` dispatches to `handle_signal_unsupported/trigger/ok/copyctx`; `default_setup()`, `test_init()`, `test_run()`, `test_result()` implement the framework; `sig_copyctx` is reserved as an internal SIGTRAP service signal. Risk: global process-wide handlers and feature state make tests intentionally single-purpose per process.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/test_signals_utils.h`
- Purpose/role: helper declarations/macros for the signal framework, including direct `prctl` syscall for GCS state, feature checks, and user-context capture.
- Key symbols/deps/risks: `gcs_set_state`, `get_gcspr_el0()`, `feats_ok()`, and `get_current_context()` which uses `brk #666` plus the SIGTRAP copy handler to obtain a kernel-populated `ucontext_t`. Study note: `get_current_context()` is the key mechanism behind most sigframe inspection tests.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/fake_sigreturn_bad_magic.c`
- Purpose/role: negative sigframe test inserting an unknown record magic and expecting kernel rejection via SIGSEGV on `rt_sigreturn`.
- Key symbols/deps/risks: fills `sf.uc` using `get_current_context()`, writes `KSFT_BAD_MAGIC` into spare reserved space, terminates the record list, then calls `fake_sigreturn()`. Integration role is to validate record-type parsing in kernel sigframe restore.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/fake_sigreturn_bad_size.c`
- Purpose/role: negative sigframe test that forges an oversized record so parsing overruns `__reserved`.
- Key symbols/deps/risks: uses `get_starting_head()` to find writable space, emits an `ESR_MAGIC` record, then inflates `head->size` past the available aligned space before `fake_sigreturn()`. Study note: comments tie the expected failure directly to kernel `valid_user_regs()`/sigframe parsing rules.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/fake_sigreturn_bad_size_for_magic0.c`
- Purpose/role: validates that the terminator record must have zero size, not just zero magic.
- Key symbols/deps/risks: creates a single record with `magic = 0` and `size = HDR_SZ`, marks the context bad, and calls `fake_sigreturn()`. This isolates a specific terminator invariant in reserved-record walking.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/fake_sigreturn_duplicated_fpsimd.c`
- Purpose/role: negative sigframe test adding a second `FPSIMD_MAGIC` record to ensure duplicate mandatory contexts are rejected.
- Key symbols/deps/risks: allocates room for `struct fpsimd_context`, appends it, writes a terminator, asserts bad context, then invokes `fake_sigreturn()`. Integration relies on `validate_reserved()` also knowing FPSIMD must be unique.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/fake_sigreturn_misaligned_sp.c`
- Purpose/role: checks kernel rejection of sigreturn from a deliberately misaligned SP.
- Key symbols/deps/risks: acquires a real `ucontext_t`, then calls `fake_sigreturn(&sf, sizeof(sf), 3)` to add 3 bytes of SP misalignment. This test is pure stack/ABI validation rather than record-content validation.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/fake_sigreturn_missing_fpsimd.c`
- Purpose/role: ensures a sigframe missing the mandatory FPSIMD record is rejected.
- Key symbols/deps/risks: locates `FPSIMD_MAGIC` in a copied real frame, overwrites it with a terminator, asserts bad context, and calls `fake_sigreturn()`. Study note: the test depends on normal frames containing FPSIMD in the copied context.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/fake_sigreturn_sme_change_vl.c`
- Purpose/role: negative SME sigframe test attempting to change streaming-SVE VL in a copied signal frame.
- Key symbols/deps/risks: `sme_get_vls()` requires at least two VLs; `fake_sigreturn_ssve_change_vl()` locates `ZA_MAGIC`, requires a bare `za_context`, rewrites `za->vl`, then executes fake sigreturn. Integration role is verifying kernel restore forbids VL mutation from userland.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/fake_sigreturn_sve_change_vl.c`
- Purpose/role: SVE analogue of the SME VL-mutation test, expecting SIGSEGV if userland edits `sve_context.vl`.
- Key symbols/deps/risks: `sve_get_vls()` gathers multiple VLs; `fake_sigreturn_sve_change_vl()` locates `SVE_MAGIC`, requires no register payload, rewrites `sve->vl`, then `fake_sigreturn()`. Study note: bare-header requirement avoids conflating unsupported VL changes with payload-size mismatches.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/fpmr_siginfo.c`
- Purpose/role: validates whether `FPMR_MAGIC` is present in signal frames exactly when hardware exposes `HWCAP2_FPMR`, and whether the captured register value matches the live register.
- Key symbols/deps/risks: `get_fpmr()` reads `S3_3_C4_C4_2`; `fpmr_present()` compares auxv capability with `get_header(..., FPMR_MAGIC, ...)`. Integration role is feature-conditioned sigframe inspection.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/gcs_exception_fault.c`
- Purpose/role: tests that an invalid Guarded Control Stack operation generates `SIGSEGV` with `SEGV_CPERR`.
- Key symbols/deps/risks: inline `gcsss1()` emits a raw system instruction; trigger uses `get_gcspr_el0() - 8` to target an invalid slot. Study note: `sanity_disabled = true` avoids token-based assumptions because this is an exception-path test, not sigframe surgery.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/gcs_frame.c`
- Purpose/role: inspects the `GCS_MAGIC` record in a grabbed signal frame and checks that reported GCS state matches current kernel-reported status and expected `GCSPR_EL0`.
- Key symbols/deps/risks: uses `prctl(PR_GET_SHADOW_STACK_STATUS)`, `get_gcspr_el0()`, then `get_header(..., GCS_MAGIC, ...)`; also verifies the signal restore token was consumed from the live GCS memory. Integration role is direct ABI validation of GCS signal-frame contents.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/gcs_prot_none_fault.c`
- Purpose/role: verifies that a mapped GCS page faults on read after `mprotect(PROT_NONE)`.
- Key symbols/deps/risks: `alloc_gcs()` calls `map_shadow_stack` via raw syscall; trigger reads once, applies `mprotect(PROT_NONE)`, sets `post_mprotect`, then reads again expecting SIGSEGV. Study note: `post_mprotect` distinguishes expected fault phase from early setup faults.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/gcs_write_fault.c`
- Purpose/role: checks that ordinary writes to a GCS page fault.
- Key symbols/deps/risks: shares `map_shadow_stack` allocation pattern with the previous test; trigger first reads then performs `gcs_page[0] = EINVAL`, expecting SIGSEGV. Integration role is access-protection validation for shadow-stack pages.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/mangle_pstate_invalid_compat_toggle.c`
- Purpose/role: edits `uc_mcontext.pstate` inside a signal handler to toggle `PSR_MODE32_BIT`, expecting kernel rejection on return.
- Key symbols/deps/risks: `mangle_invalid_pstate_run()` mutates the live `ucontext_t`; `sig_trig = SIGUSR1`, `sig_ok = SIGSEGV`. Study note: this is one of several direct kernel `valid_user_regs()` adversarial tests.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/mangle_pstate_invalid_daif_bits.c`
- Purpose/role: negative test that sets illegal DAIF mask bits in the saved `pstate`.
- Key symbols/deps/risks: ORs `PSR_D_BIT | PSR_A_BIT | PSR_I_BIT | PSR_F_BIT` into the handler-provided context, then relies on kernel restore rejection. Integration is identical to other PSTATE-mangling cases but isolates interrupt-mask validation.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/mangle_pstate_invalid_mode_el1h.c`
- Purpose/role: instantiates the template that forces return to `PSR_MODE_EL1h`, which userspace must not request.
- Key symbols/deps/risks: all logic comes from `DEFINE_TESTCASE_MANGLE_PSTATE_INVALID_MODE(1h)` in the shared template. Study note: this file is mainly a build-time test instantiation.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/mangle_pstate_invalid_mode_el1t.c`
- Purpose/role: template instantiation for invalid return to `EL1t`.
- Key symbols/deps/risks: generated `tde` names/descriptions encode the target mode; runtime behavior is the same as other invalid-mode cases. Integration role is mode-specific coverage expansion.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/mangle_pstate_invalid_mode_el2h.c`
- Purpose/role: template instantiation for invalid return to `EL2h`.
- Key symbols/deps/risks: uses shared handler logic from the template to clear `PSR_MODE_MASK` then force `PSR_MODE_EL2h`. Study note: these files collectively test exception-level escalation rejection.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/mangle_pstate_invalid_mode_el2t.c`
- Purpose/role: template instantiation for invalid return to `EL2t`.
- Key symbols/deps/risks: identical framework semantics to the other mode tests; only the target bits differ. Integration is through standalone binary generation by the signal Makefile.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/mangle_pstate_invalid_mode_el3h.c`
- Purpose/role: template instantiation for invalid return to `EL3h`.
- Key symbols/deps/risks: leverages common `SIGUSR1` trigger plus SIGSEGV expectation from the macro-generated `tde`. Study note: tests secure-monitor mode escalation rejection from userland.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/mangle_pstate_invalid_mode_el3t.c`
- Purpose/role: template instantiation for invalid return to `EL3t`.
- Key symbols/deps/risks: same generated control flow as sibling mode files; only the programmed `PSR_MODE_EL3t` differs. Role is coverage completeness for reserved privileged modes.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/mangle_pstate_invalid_mode_template.h`
- Purpose/role: macro template that emits both the handler and testcase descriptor for invalid-mode sigreturn tests.
- Key symbols/deps/risks: `DEFINE_TESTCASE_MANGLE_PSTATE_INVALID_MODE(_mode)` rewrites `uc->uc_mcontext.pstate` and emits a `tde` with `sig_trig = SIGUSR1`, `sig_ok = SIGSEGV`, `sanity_disabled = true`. Study note: this is pure code-generation infrastructure.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/poe_siginfo.c`
- Purpose/role: validates presence and value capture of `POR_EL0`/POE state in signal frames.
- Key symbols/deps/risks: `get_por_el0()` reads `S3_3_C10_C2_4`; `poe_present()` checks `HWCAP2_POE`, locates `POE_MAGIC`, and compares saved vs live register values. Integration mirrors the FPMR/TPIDR2 siginfo-style tests.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/sme_trap_no_sm.c`
- Purpose/role: confirms SME instructions trap with SIGILL when streaming mode is not enabled.
- Key symbols/deps/risks: trigger emits raw `SMSTART ZA` plus `ADDHA` instruction sequence; testcase requires `FEAT_SME` and treats SIGILL as success. Study note: the feature requirement exists because the instruction bytes themselves must decode on the CPU.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/sme_trap_non_streaming.c`
- Purpose/role: checks that a non-streaming-compatible instruction traps while in streaming mode.
- Key symbols/deps/risks: trigger enters SM, executes `cnt v0.16b, v0.16b`, then exits SM; `feats_incompatible = FEAT_SME_FA64` excludes CPUs where FA64 changes legality. Integration role is instruction-compatibility validation, not frame inspection.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/sme_trap_za.c`
- Purpose/role: verifies that accessing ZA without enabling it generates SIGILL.
- Key symbols/deps/risks: trigger emits raw `ZERO ZA`; handler just treats SIGILL as success. Study note: unlike some SME tests, this one does not require explicit feature gating in the descriptor beyond runtime execution behavior.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/sme_vl.c`
- Purpose/role: checks that `za_context.vl` in a signal frame matches `PR_SME_GET_VL`.
- Key symbols/deps/risks: `get_sme_vl()` caches current VL; `sme_vl()` grabs a real frame, locates `ZA_MAGIC`, and compares `za->vl`. Integration role is positive sigframe-content validation for SME.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/ssve_regs.c`
- Purpose/role: validates streaming-SVE (`SVE_MAGIC` with `SVE_SIG_FLAG_SM`) signal records across supported SME VLs.
- Key symbols/deps/risks: `sme_get_vls()` enumerates VLs; `setup_ssve_regs()` enters streaming mode; `do_one_sme_vl()` sets VL, captures context, checks header size/flag/VL, and confirms `SVCR` is clear after context capture. Study note: this is one of the more precise positive ABI tests.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/ssve_za_regs.c`
- Purpose/role: validates coexistence of streaming-SVE and ZA records when both are enabled.
- Key symbols/deps/risks: `setup_regs()` enables both SM and ZA; `do_one_sme_vl()` locates `SVE_MAGIC` and `ZA_MAGIC`, checks both VLs and the streaming flag, and verifies ZA register payload is all zeroes. Integration role is combined-context ABI coverage.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/sve_regs.c`
- Purpose/role: positive SVE sigframe test ensuring `SVE_MAGIC` exists and reports the configured VL when SVE registers are live.
- Key symbols/deps/risks: `setup_sve_regs()` uses `RDVL` to ensure SVE state exists; `do_one_sve_vl()` sets each supported VL and checks the captured record. Study note: actual register-data content is not validated here, only presence/size/VL.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/sve_vl.c`
- Purpose/role: checks that a signal frame’s SVE VL matches `PR_SVE_GET_VL`.
- Key symbols/deps/risks: `get_sve_vl()` caches current VL; `sve_vl()` captures a frame, locates `SVE_MAGIC`, and compares `sve->vl`. This is the SVE counterpart of `sme_vl.c`.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/testcases.c`
- Purpose/role: validation library for walking and checking arm64 signal-frame reserved records, plus helpers for finding writable insertion points.
- Key symbols/deps/risks: `validate_reserved()` is the core parser handling FPSIMD/SVE/ZA/ZT/FPMR/GCS/EXTRA/POE/TPIDR2 records; `validate_*_context()` check record-specific invariants; `get_starting_head()` finds reclaimable space, optionally discarding `EXTRA_CONTEXT`. Integration role is essential for both positive validation and pre-flight sanity of adversarial fake frames.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/testcases.h`
- Purpose/role: shared macros and declarations for signal testcase authors, especially for manipulating reserved-record areas inside copied sigframes.
- Key symbols/deps/risks: context flags (`FPSIMD_CTX`, `ZA_CTX`, etc.), helper macros like `GET_SF_RESV_HEAD`, `ASSERT_GOOD_CONTEXT`, `ASSERT_BAD_CONTEXT`, `GET_RESV_NEXT_HEAD`, `write_terminator_record()`, and `struct fake_sigframe`. Study note: these macros codify sigframe layout knowledge and are used pervasively across testcases.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/tpidr2_restore.c`
- Purpose/role: verifies that TPIDR2 is restored after a signal handler mutates it.
- Key symbols/deps/risks: `save_tpidr2()` snapshots the initial register, `modify_tpidr2()` increments it in-handler, and `check_tpidr2()` compares post-handler state with the snapshot. Integration role is restore-path validation rather than frame-layout inspection.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/tpidr2_siginfo.c`
- Purpose/role: checks whether `TPIDR2_MAGIC` is present in signal frames exactly when SME exists, and whether the captured value matches the live register at signal time.
- Key symbols/deps/risks: `get_tpidr2()` reads `S3_3_C13_C0_5`; `tpidr2_present()` combines auxv gating with sigframe inspection. Study note: the comment explicitly acknowledges libc ownership of TPIDR2, so the value comparison is timing-sensitive by design.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/za_no_regs.c`
- Purpose/role: validates ZA context shape when ZA is disabled: record present, VL correct, but no register payload.
- Key symbols/deps/risks: iterates supported SME VLs, captures a frame without enabling ZA, expects `head->size == ZA_SIG_REGS_OFFSET`. Integration role is negative payload/positive header coverage for ZA ABI.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/za_regs.c`
- Purpose/role: validates ZA context shape and zeroed payload when ZA is enabled.
- Key symbols/deps/risks: `setup_za_regs()` enables ZA; `do_one_sme_vl()` checks `ZA_MAGIC`, size via `ZA_SIG_CONTEXT_SIZE()`, zero-filled register storage, and that `SVCR` ends clear after context capture. Study note: this is the positive counterpart to `za_no_regs.c`.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/zt_no_regs.c`
- Purpose/role: ensures ZT context is absent when ZA is disabled.
- Key symbols/deps/risks: `zt_no_regs_run()` simply grabs context and asserts `get_header(..., ZT_MAGIC, ...) == NULL`; requires `FEAT_SME2`. Integration role is straightforward absence testing for a newer sigframe record type.

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/zt_regs.c`
- Purpose/role: validates presence and zeroed payload of ZT register data when ZA is enabled.
- Key symbols/deps/risks: `enable_za()` enters ZA mode; `zt_regs_run()` locates `ZT_MAGIC`, requires `nregs > 0`, allocates a zero buffer of `ZT_SIG_REGS_SIZE(nregs)`, and compares payload bytes. Study note: unlike the ZA tests, this one dynamically sizes its zero buffer from the captured record.

## `sources/bpf-next/tools/testing/selftests/arm64/tags/Makefile`
- Purpose/role: minimal build file for the tagged-address syscall selftest.
- Key symbols/deps/risks: adds `$(KHDR_INCLUDES)`, builds `tags_test`, then includes `../../lib.mk`. Integration role is simple, but kernel-header include wiring matters because the test uses prctl and utsname ABI.

## `sources/bpf-next/tools/testing/selftests/arm64/tags/tags_test.c`
- Purpose/role: verifies that a syscall (`uname`) accepts a tagged userspace pointer when tagged-address ABI is enabled.
- Key symbols/deps/risks: `SHIFT_TAG`/`SET_TAG` craft a top-byte tag; test conditionally enables `PR_TAGGED_ADDR_ENABLE`, tags the `malloc`ed `struct utsname *`, then expects `uname(ptr)` to succeed. Study note: this is a TBI/tagged-address ABI smoke test, not an MTE test.

## `sources/bpf-next/tools/testing/selftests/bpf/Makefile`
- Purpose/role: large build/orchestration file for BPF selftests, including host/target libbpf/bpftool builds, kernel modules, BPF object compilation, skeleton generation, docs, and multi-flavor test runners.
- Key symbols/deps/risks: key build axes include `TEST_GEN_PROGS`, `TEST_GEN_PROGS_EXTENDED`, `TEST_KMODS`, `BPFOBJ`, `DEFAULT_BPFTOOL`, `VMLINUX_BTF`, and the `DEFINE_TEST_RUNNER`/`DEFINE_TEST_RUNNER_RULES` macros that generate runner-specific build graphs. Study note: this file is central infrastructure and encodes many ABI/toolchain assumptions, especially around Clang/BPF, BTF availability, and cross-compilation.

## `sources/bpf-next/tools/testing/selftests/bpf/autoconf_helper.h`
- Purpose/role: tiny compatibility header that supplies selected config macros when generated kernel headers are unavailable.
- Key symbols/deps/risks: if `HAVE_GENHDR` is set it includes `autoconf.h`; otherwise it synthesizes `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS` for a few architectures. Integration role is compile-time portability glue.

## `sources/bpf-next/tools/testing/selftests/bpf/bench.c`
- Purpose/role: generic user-space benchmark runner for BPF selftests, handling CLI parsing, benchmark selection, setup, thread creation, sampling, timing, affinity, and final reporting.
- Key symbols/deps/risks: global `env`, `bench`, and `state`; `setup_libbpf()`, `parse_cmdline_args_*()`, `setup_timer()`, `setup_benchmark()`, `collect_measurements()`, and the large `benchs[]` registry drive execution. Risk: benchmarks run until signaled by time or an explicit `bench_force_done()`, so correctness depends on per-benchmark producer loops and measurement hooks.

## `sources/bpf-next/tools/testing/selftests/bpf/bench.h`
- Purpose/role: public interface for the benchmark framework and shared result/stat structures.
- Key symbols/deps/risks: defines `struct env`, `struct bench_res`, `struct bench`, `struct cpu_set`, plus reporting helper prototypes and `atomic_*` wrappers. Study note: this is the contract every `benchs/*.c` file implements against.

## `sources/bpf-next/tools/testing/selftests/bpf/bench_bpf_timing.h`
- Purpose/role: interface and state carrier for latency-style BPF benchmark timing, where BPF programs record per-CPU timing samples into BSS arrays.
- Key symbols/deps/risks: `struct bpf_bench_timing` tracks sample pointers, per-CPU indices, batch-iteration tuning, warmup, and machine-readable output; `BENCH_TIMING_INIT` wires a skeleton’s BSS into the struct. Integration role is specialized support for microbenchmarks like `bpf-nop`.

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_bloom_filter_map.c`
- Purpose/role: benchmark suite for bloom-filter maps and bloom-assisted hashmap lookup/update/false-positive behavior.
- Key symbols/deps/risks: `args` configures entries/hash functions/value size; `setup_skeleton()` sizes maps and loads `bloom_filter_bench.skel.h`; `populate_maps()` fills maps with random values; benchmark variants differ only in skeleton flags and attached program (`bloom_lookup`, `bloom_update`, `bloom_hashmap_lookup`). Risk: map population and statistic collection rely on BSS/shared-memory coordination plus per-CPU counters.

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_bpf_crypto.c`
- Purpose/role: benchmark harness for BPF crypto helpers/programs, measuring encrypt/decrypt throughput via `bpf_prog_test_run_opts()`.
- Key symbols/deps/risks: `crypto_args` configures payload length and cipher; `crypto_setup()` opens `crypto_bench.skel.h`, sets key/cipher/BSS fields, runs a setup program, and prepares random input; producer repeatedly test-runs the selected encrypt/decrypt program. Study note: this benchmark avoids attach points entirely and uses direct prog invocation.

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_bpf_hashmap_full_update.c`
- Purpose/role: benchmark for repeated full-map update loops inside a BPF program.
- Key symbols/deps/risks: loads `bpf_hashmap_full_update_bench.skel.h`, sets `bss->nr_loops`, attaches the benchmark program, pre-fills `hash_map_bench`, and reports per-CPU events/sec from `percpu_time[]`. Integration role is simple trigger-via-syscall plus final time-derived throughput reporting.

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_bpf_hashmap_lookup.c`
- Purpose/role: configurable hashmap lookup benchmark with tunable key size, map flags, max entries, populated entries, and loop count.
- Key symbols/deps/risks: `bench_hashmap_lookup_argp` parses runtime knobs; `setup()` sizes `hash_map_bench`, seeds deterministic/randomized keys in BSS, populates the map, and attaches the benchmark program; `hashmap_report_final()` derives mean/stddev from per-CPU timing samples. Study note: key material uses `patch_key()` to make the first word deterministic while leaving the remainder randomized.

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_bpf_loop.c`
- Purpose/role: throughput benchmark for the `bpf_loop` helper.
- Key symbols/deps/risks: single runtime knob `nr_loops`; `setup()` opens/loads `bpf_loop_bench.skel.h`, attaches the benchmark program, and writes `bss->nr_loops`; producer triggers via `getpgid` syscall, while `measure()` drains `bss->hits`. Integration role is a minimal helper-focused microbenchmark.

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_bpf_nop.c`
- Purpose/role: low-level latency benchmark for a near-no-op BPF program using the timing subsystem instead of throughput counters.
- Key symbols/deps/risks: opens `bpf_nop_bench.skel.h`, captures `prog_fd`, initializes `struct bpf_bench_timing` with `BENCH_TIMING_INIT`, calibrates batch size with `bpf_bench_calibrate()`, and runs for a long fixed duration until timing logic stops it. Study note: this benchmark is about ns/op distribution, not ops/sec.

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_bpf_timing.c`
- Purpose/role: implementation of BPF timing sample collection, outlier filtering, statistics, reporting, and batch-size calibration.
- Key symbols/deps/risks: `collect_samples()` flattens per-CPU BSS timing buffers; `filter_outliers_iqr()` trims extremes; `compute_stats()` derives min/max/median/p99/mean/stddev; `bpf_bench_timing_measure()` controls warmup and completion; `bpf_bench_calibrate()` estimates a batch size targeting about 10 ms and checks linearity with a 2N/N ratio. Risk: results depend on accurate skeleton BSS layout and can still be noisy enough to trigger only a warning, not failure.
