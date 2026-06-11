## `sources/bpf-next/tools/testing/selftests/arm64/fp/fp-pidbench.S`
- Purpose: tiny arm64 syscall-overhead benchmark that compares `getpid` cost before SVE use, after one SVE instruction, per-syscall SVE use, and non-SVE execution after SVE.
- Important symbols: `test_loop` macro wraps timing with `CNTVCT_EL0`; `_start` prints iteration count, probes SVE via `ID_AA64PFR0_EL1`, uses `rdvl`.
- Dependencies: `asm/unistd.h` for syscall numbers, local `assembler.h` helpers (`puts`, `putdec`), `.arch_extension sve`.
- Integration role: standalone selftest binary intended to isolate kernel/userspace vector-state transition cost from libc/toolchain effects.
- Risks/study notes: direct EL1 feature register read assumes visibility from EL0 in the test environment; timing uses raw counter without frequency normalization; the “no hwcap in asm” comment explains why support detection is ad hoc.

## `sources/bpf-next/tools/testing/selftests/arm64/fp/fp-ptrace-asm.S`
- Purpose: assembly half of the ptrace FP/SVE/SME test; loads child register state from globals, stops for parent inspection/modification, then stores resulting state back.
- Important symbols: exported `load_and_save`; feature flags in `x0`; uses globals like `v_in/out`, `z_in/out`, `p_in/out`, `ffr_in/out`, `za_in/out`, `zt_in/out`, `fpmr_in/out`, `svcr_in/out`, `sve_vl_out`, `sme_vl_out`.
- Dependencies: `fp-ptrace.h` feature-bit definitions and `sme-inst.h` raw SME/FPMR/ZA/ZT macros; relies on `brk #0` synchronization with parent ptracer.
- Integration role: precise register exerciser for `fp-ptrace.c`, avoiding compiler/libc interference in advanced architectural state handling.
- Risks/study notes: restore epilogue looks suspicious: `ldp x11, x12, [sp, #-0x10]` should usually post-increment from `[sp], #0x10`; this is worth checking against surrounding stack discipline. Logic carefully distinguishes SVE vs streaming SVE, FA64-gated FFR, ZA enablement, and ZT availability.

## `sources/bpf-next/tools/testing/selftests/arm64/fp/fp-ptrace.c`
- Purpose: main exhaustive ptrace regression suite for arm64 FP/FPSIMD, SVE, streaming SVE, ZA, ZT, and FPMR state.
- Important symbols/config: large global input/expected/output buffers sized with kernel sigcontext macros; `test_config` models input/expected VL and `SVCR`; `test_definition` encapsulates each write scenario; `base_test_defs`, `sve_test_defs`, `za_test_defs`, `zt_test_defs` build the matrix.
- Dependencies: `ptrace`, `process_vm_readv`, `prctl(PR_SVE_SET_VL/PR_SME_SET_VL)`, `getauxval` HWCAP/HWCAP2, arm64 regset ABI headers, `kselftest`.
- Integration role: orchestrates child setup (`load_and_save()` in assembly), parent-side regset reads/writes, cross-checks kernel ptrace ABI against child-visible saved state, and enumerates supported VL combinations.
- Risks: heavy combinatorics; correctness depends on subtle architecture rules about SM/ZA/FA64/VL changes flushing other state. There are a few likely bugs/typos worth study: `check_ptrace_values_sve()` and `check_ptrace_values_ssve()` use global `svcr_in` instead of `config->svcr_in`; `fpmr_out` is not explicitly zeroed on supported systems in `set_initial_values`; support predicates are easy to misread because they encode architectural invalid combinations rather than mere feature presence.
- Study notes: good reference for Linux arm64 regset ABI layout and side effects of writing one vector state via another regset format.

## `sources/bpf-next/tools/testing/selftests/arm64/fp/fp-ptrace.h`
- Purpose: shared bit definitions for `SVCR` state and test feature flags.
- Important symbols: `SVCR_SM`, `SVCR_ZA`; `HAVE_SVE`, `HAVE_SME`, `HAVE_SME2`, `HAVE_FA64`, `HAVE_FPMR`.
- Dependencies: included by C and assembly pieces of the ptrace test.
- Integration role: keeps parent test logic and assembly loader/saver aligned on the bit layout passed in `x0`.
- Risks/study notes: simple header, but any bit drift would silently corrupt feature gating across the whole suite.

## `sources/bpf-next/tools/testing/selftests/arm64/fp/fp-stress.c`
- Purpose: stress harness that launches many FP/SVE/SME/ZA/ZT worker binaries and periodically signals them to provoke save/restore and signal-frame activity.
- Important symbols/config: `child_data`, `SIGNAL_INTERVAL_MS`, `startup_pipe` barrier, `probe_vls()`, `start_fpsimd/kernel/sve/ssve/za/zt()`.
- Dependencies: external worker binaries (`fpsimd-test`, `kernel-test`, `sve-test`, `ssve-test`, `za-test`, `zt-test`), `epoll`, `prctl`, HWCAP detection, `kselftest`.
- Integration role: top-level concurrency/stress driver for the whole FP selftest family.
- Risks/study notes: children are identified as “running” once they emit any output, so a silent early failure can skew timing; startup uses inherited VL via `PR_SVE_VL_INHERIT` / `PR_SME_SET_VL`; note likely typo in `start_za()` using `PR_SVE_VL_INHERIT` with SME setter rather than `PR_SME_VL_INHERIT`.

## `sources/bpf-next/tools/testing/selftests/arm64/fp/fpsimd-test.S`
- Purpose: pure-assembly FPSIMD context-switch integrity test that repeatedly writes deterministic patterns to `V0..V31`, yields, and verifies persistence across preemption and signals.
- Important symbols: `setv/getv` generated accessors, `pattern`, `setup_vreg`, `check_vreg`, signal handlers, `_start` loop.
- Dependencies: local `assembler.h` and `asm-offsets.h`; syscalls only, no libc.
- Integration role: worker binary used directly and as `kernel-test` fallback when AF_ALG/kernel-FP crypto is unavailable.
- Risks/study notes: intentionally fixed `MAXVL_B` to 128-bit FPSIMD lanes; uses signal handlers that corrupt live vector regs to ensure signal return restores state. `check_vreg` depends on `x6` holding vector-byte length from generated accessors/macros, so understanding `assembler.h` is important.

## `sources/bpf-next/tools/testing/selftests/arm64/fp/kernel-test.c`
- Purpose: stresses kernel-mode FP usage by repeatedly hashing data through AF_ALG drivers implemented with arm64 FP/SIMD instructions.
- Important symbols/config: `drivers[]` whitelist of interesting hash backends; `create_socket()` parses `/proc/crypto`, binds AF_ALG hash socket, and sets up zero-copy pipe/splice path; `compute_digest()` loops `vmsplice` + `splice` + `recv`.
- Dependencies: AF_ALG (`linux/if_alg.h`), `/proc/crypto`, signals, and optionally `fpsimd-test` fallback.
- Integration role: one of the `fp-stress` workers, specifically aimed at kernel save/restore around in-kernel crypto code.
- Risks/study notes: `/proc/crypto` parsing is brittle but acceptable for test code; fallback path execs `./fpsimd-test`; the chosen backend list bakes in current arm64 driver names and can age.

## `sources/bpf-next/tools/testing/selftests/arm64/fp/rdvl-sme.c`
- Purpose: tiny helper binary that prints the current SME vector length via inline assembly wrapper.
- Important symbols: `main()`, `rdvl_sme()`.
- Dependencies: `rdvl.h` / `rdvl.S`.
- Integration role: used by `vec-syscfg.c` to inspect child default SME VL after exec.
- Risks/study notes: intentionally minimal; output format is a single integer plus newline.

## `sources/bpf-next/tools/testing/selftests/arm64/fp/rdvl-sve.c`
- Purpose: tiny helper binary that prints the current SVE vector length.
- Important symbols: `main()`, `rdvl_sve()`.
- Dependencies: `rdvl.h` / `rdvl.S`.
- Integration role: child probe executable for SVE default-VL inheritance tests.
- Risks/study notes: same role as `rdvl-sme.c`, but for SVE.

## `sources/bpf-next/tools/testing/selftests/arm64/fp/rdvl.S`
- Purpose: assembly implementations of `rdvl_sve()` and `rdvl_sme()`.
- Important symbols: exported `rdvl_sve`, `rdvl_sme`; uses `rdvl` and macro `rdsvl`.
- Dependencies: `sme-inst.h` for `rdsvl`; `.arch_extension sve`; includes BTI-compatible `hint 34`.
- Integration role: shared low-level primitive for tests that need the actual active vector length rather than `prctl()`’s reported value.
- Risks/study notes: very good ABI reference for the difference between SVE and SME vector-length reads.

## `sources/bpf-next/tools/testing/selftests/arm64/fp/rdvl.h`
- Purpose: header declaring `rdvl_sme()` and `rdvl_sve()`.
- Integration role: shared interface between tiny helper binaries and larger C tests.
- Risks/study notes: no surprises.

## `sources/bpf-next/tools/testing/selftests/arm64/fp/sme-inst.h`
- Purpose: compatibility macro layer for SME/FPMR/ZA/ZT instructions that may not be accepted directly by older assemblers.
- Important symbols: `REG_FPMR`, `rdsvl`, `smstop`, `smstart_za`, `smstart_sm`, `_ldr_za`, `_str_za`, `_ldr_zt`, `_str_zt`.
- Dependencies: included by assembly tests needing SME raw encodings.
- Integration role: central binary-tooling shim letting selftests encode emerging arm64 SME instructions regardless of toolchain support.
- Risks/study notes: exact instruction encodings are critical; any mismatch breaks multiple binaries. This file is one of the key ABI/toolchain adaptation points in the subset.

## `sources/bpf-next/tools/testing/selftests/arm64/fp/sve-probe-vls.c`
- Purpose: enumerates SVE vector lengths supported by the current system and validates them against `rdvl`.
- Important symbols/config: loops `vq` from `SVE_VQ_MAX` downward, calls `prctl(PR_SVE_SET_VL)`, checks `sve_vl_valid()`, stores discovered `vqs`.
- Dependencies: HWCAP_SVE, `prctl`, sigcontext SVE helpers, `rdvl_sve()`, `kselftest`.
- Integration role: standalone capability/probing selftest and simple sanity check of kernel/userspace VL reporting.
- Risks/study notes: enumeration trusts that unsupported requests round to a supported VL; prints discovered VLs in ascending order after pass results.

## `sources/bpf-next/tools/testing/selftests/arm64/fp/sve-ptrace.c`
- Purpose: older focused ptrace test for SVE and streaming SVE regsets, including VL changes, inherit flag, FPSIMD-format access, and SVE-data round trips.
- Important symbols/config: `vec_type` table abstracts SVE vs SSVE; `get_sve()/set_sve()`, `ptrace_set_get_vl()`, `ptrace_set_sve_get_sve_data()`, `ptrace_set_fpsimd_get_sve_data()`.
- Dependencies: ptrace regsets `NT_ARM_SVE`/`NT_ARM_SSVE`, `prctl`, sigcontext SVE macros, `kselftest`.
- Integration role: targeted ABI contract tester complementary to the broader `fp-ptrace.c`.
- Risks/study notes: explicitly limits coverage to `TEST_VQ_MAX 17` to avoid huge loops; big-endian paths are skipped for data-interpretation tests; useful for understanding SVE regset header sizing/resizing rules.

## `sources/bpf-next/tools/testing/selftests/arm64/fp/sve-test.S`
- Purpose: assembly stress binary for SVE or SSVE context preservation across signal delivery and scheduling.
- Important symbols: generated `setz/getz/setp/getp`, `setup_zreg`, `setup_preg`, `setup_ffr`, `check_zreg`, `check_preg`, `check_ffr`, optional `SSVE` build path.
- Dependencies: `assembler.h`, `asm-offsets.h`, `sme-inst.h`; `.arch_extension sve`.
- Integration role: used by `fp-stress` for classic SVE and streaming-SVE worker binaries.
- Risks/study notes: distinguishes SSVE with preprocessor guards, especially around FFR which does not exist in base SME; validates constant VL and, in SSVE mode, validates `SVCR`. Like other asm tests it relies on helper macros to establish current register byte lengths.

## `sources/bpf-next/tools/testing/selftests/arm64/fp/vec-syscfg.c`
- Purpose: tests procfs and `prctl()` interfaces controlling default/current SVE and SME vector lengths, including inheritance and `_ONEXEC`.
- Important symbols/config: `vec_data[]` table for SVE/SME, `proc_read_default`, `proc_write_min/max`, `prctl_set_no_child`, `prctl_set_for_child`, `prctl_set_onexec`, `prctl_set_all_vqs`, `change_sve_with_za`.
- Dependencies: `/proc/sys/abi/*_default_vector_length`, `rdvl-*` helper binaries, `prctl`, HWCAP detection, `kselftest`.
- Integration role: system-configuration level validation rather than raw register-state testing.
- Risks/study notes: root required for procfs writes; `change_sve_with_za()` intentionally only smoke-tests “can still use SME after SVE VL change” and leaves a TODO for actual ZA preservation verification.

## `sources/bpf-next/tools/testing/selftests/arm64/fp/vlset.c`
- Purpose: CLI utility that sets SVE or SME vector-length state for a command using `prctl(...SET_VL_ONEXEC...)` then `execvp()`.
- Important symbols/config: options `--force`, `--inherit`, `--no-inherit`, `--max`, `--sme`; `set_ctl/get_ctl` switch between SVE and SME.
- Dependencies: HWCAP_SVE check, `prctl`, `execvp`, sigcontext VL masks/constants.
- Integration role: helper tool for manual or scripted testing of vector-length inheritance behavior.
- Risks/study notes: HWCAP presence check only covers SVE even in `--sme` mode; flags validation uses bit-mask logic that is terse and worth rereading before modification.

## `sources/bpf-next/tools/testing/selftests/arm64/fp/za-fork-asm.S`
- Purpose: assembly portion of ZA fork inheritance test; initializes ZA with a sentinel and verifies ZA/SVCR state after fork.
- Important symbols: `fork_test`, `verify_fork`, `MAGIC`, `scratch`, calls into `fork_test_c`.
- Dependencies: `sme-inst.h` for `smstart_za`, `_ldr_za`, `_str_za`.
- Integration role: guarantees direct architectural ZA manipulation without compiler interference; C side handles process control.
- Risks/study notes: only checks one word of one ZA vector, so this is a targeted inheritance smoke test, not a full matrix/state integrity test.

## `sources/bpf-next/tools/testing/selftests/arm64/fp/za-fork.c`
- Purpose: process-control side of the ZA fork inheritance test.
- Important symbols: `fork_test_c()`, `main()`, `EXPECTED_TESTS`.
- Dependencies: asm functions `fork_test()`/`verify_fork()`, nolibc-style environment, `kselftest`, `/proc/sys/abi/sme_default_vector_length` presence check as SME support proxy.
- Integration role: validates that parent and child both retain initialized ZA state across `fork()`.
- Risks/study notes: child inverts conventional success by `exit(1)` on success and `exit(0)` on failure, then parent interprets accordingly; odd but intentional in current logic.

## `sources/bpf-next/tools/testing/selftests/arm64/fp/za-ptrace.c`
- Purpose: focused ptrace test for ZA regset, VL setting, ZA-disabled header-only reads, and ZA payload round-trips.
- Important symbols: `get_za()/set_za()`, `ptrace_set_get_vl`, `ptrace_set_no_data`, `ptrace_set_get_data`.
- Dependencies: `NT_ARM_ZA`, SME `prctl`, sigcontext ZA macros, `kselftest`.
- Integration role: dedicated ZA ABI checker, narrower than `fp-ptrace.c`.
- Risks/study notes: likely bug in `ksft_test_result(new_za->vl = prctl_vl, ...)` using assignment rather than comparison, which mutates the readback and weakens the check.

## `sources/bpf-next/tools/testing/selftests/arm64/fp/za-test.S`
- Purpose: assembly stress worker for SME ZA context preservation under preemption and signal delivery.
- Important symbols: `setup_za`, `check_za`, `pattern`, signal handlers, `_start` loop with `smstart_za`.
- Dependencies: `assembler.h`, `asm-offsets.h`, `sme-inst.h`, `rdsvl`.
- Integration role: worker launched by `fp-stress`.
- Risks/study notes: validates both vector length stability and `SVCR` (`ZA=1, SM=0`); signal irritator resets ZA via `smstop; smstart_za`, ensuring signal return must restore prior contents.

## `sources/bpf-next/tools/testing/selftests/arm64/fp/zt-ptrace.c`
- Purpose: ptrace test for SME2 `ZT0`, including read behavior with ZA disabled, write/read round-trip, and side effects on ZA enablement.
- Important symbols: `get_za()/set_za()`, `get_zt()/set_zt()`, `ptrace_za_disabled_read_zt`, `ptrace_set_get_zt`, `ptrace_enable_za_via_zt`.
- Dependencies: `NT_ARM_ZA`, `NT_ARM_ZT`, `PR_SME_GET_VL`, SME2 HWCAP.
- Integration role: exercises newly added ZT regset semantics separately from the broader ptrace suite.
- Risks/study notes: `ptrace_enable_za_via_zt()` appears logically inverted in two places: it treats successful `get_za()` as failure (`if (get_za(...))`) and then flags non-zero ZA data as an error even though message says it “should be non-zero.” Worth treating as a likely buggy test or intentionally catching a kernel contract nuance that needs confirmation.

## `sources/bpf-next/tools/testing/selftests/arm64/fp/zt-test.S`
- Purpose: assembly stress worker for ZT0 context preservation.
- Important symbols: `setup_zt`, `check_zt`, `pattern`, `smstart_za`, signal handlers.
- Dependencies: `assembler.h`, `asm-offsets.h`, `sme-inst.h`.
- Integration role: launched by `fp-stress` when SME2 is present.
- Risks/study notes: relies on ZA-enabled, non-streaming SME state (`SVCR` check expects `ZA=1, SM=0`); irritator resets ZT indirectly by stopping/restarting ZA.

## `sources/bpf-next/tools/testing/selftests/arm64/gcs/Makefile`
- Purpose: build rules for Guarded Control Stack selftests.
- Important config: `TEST_GEN_PROGS`, `TEST_GEN_PROGS_EXTENDED`, `LDLIBS+=-lpthread`; `basic-gcs` is built `-nostdlib -nostdinc -static` against nolibc; selected asm binaries use direct `$(CC) -nostdlib`.
- Dependencies: shared `../../lib.mk`, nolibc include path, system `usr/include`.
- Integration role: enforces low-level/no-libc builds where dynamic linker/toolchain GCS interaction would be a confounder.
- Risks/study notes: build flags are part of the test design here, not incidental; `gcs-stress-thread`, `gcspushm`, and `gcsstr` intentionally avoid libc entirely.

## `sources/bpf-next/tools/testing/selftests/arm64/gcs/asm-offsets.h`
- Purpose: placeholder/empty header.
- Integration role: likely exists for consistency with assembly include patterns elsewhere.
- Risks/study notes: no symbols; if assembly starts depending on offsets, this file will need real generated content.

## `sources/bpf-next/tools/testing/selftests/arm64/gcs/basic-gcs.c`
- Purpose: foundational GCS enablement and behavior smoke tests using nolibc-style direct syscalls.
- Important symbols/config: `gcs_set_status()`, `read_status()`, `map_guarded_stack()`, `test_fork()`, `test_vfork()`, `tests[]`; uses `PR_{GET,SET}_SHADOW_STACK_STATUS` and `__NR_map_shadow_stack`.
- Dependencies: `gcs-util.h`, HWCAP_GCS, `linux/prctl.h`, `asm/mman.h`, `kselftest`.
- Integration role: validates kernel GCS control plane and basic runtime semantics before more targeted tests.
- Risks/study notes: fixed `page_size = 65536` because nolibc lacks `sysconf`; the mode-setting helper explicitly zeroes unused syscall args because kernel validates them.

## `sources/bpf-next/tools/testing/selftests/arm64/gcs/gcs-locking.c`
- Purpose: harness-based tests for shadow-stack mode locking semantics.
- Important symbols/config: `TEST(lock_all_modes)`, `valid_modes` fixture variants for mode combinations, `my_syscall2` raw two-arg syscall wrapper, tests for enable-lock-disable and lock-enable ordering.
- Dependencies: `kselftest_harness.h`, `gcs-util.h`, HWCAP_GCS, `prctl`.
- Integration role: checks one specific kernel API contract: locked mode bits must become immutable while unrelated bits remain mutable.
- Risks/study notes: assumes GCS is initially disabled and that each harness test gets a fresh forked process; this precondition is explicitly documented and important.

## `sources/bpf-next/tools/testing/selftests/arm64/gcs/gcs-stress-thread.S`
- Purpose: standalone thread/process that enables GCS then loops with recursion and syscalls to stress shadow-stack save/restore and migration.
- Important symbols: `_start`, `recurse1/recurse2`, `segv_handler`, `setsignal`, direct `PR_SET_SHADOW_STACK_STATUS`.
- Dependencies: raw syscalls only; defines its own print and signal helpers locally.
- Integration role: worker binary for `gcs-stress.c`.
- Risks/study notes: alternates two recursion trees to vary GCS contents; SIGSEGV handler disables GCS before logging to avoid recursive faults; good low-level reference for GCS-specific signal triage (`SEGV_CPERR`).

## `sources/bpf-next/tools/testing/selftests/arm64/gcs/gcs-stress.c`
- Purpose: multi-child stress harness for GCS worker threads.
- Important symbols/config: `child_data`, `start_thread()`, `startup_pipe`, `epoll` loop, timeout handling, `child_tickle()` sends `SIGUSR1`.
- Dependencies: `gcs-stress-thread` binary, HWCAP_GCS, `epoll`, `fork/exec`, `kselftest`.
- Integration role: top-level concurrency/stress runner for GCS context switching.
- Risks/study notes: counts timeout in 100 ms quanta after all children have emitted startup output; error handling tracks both exit code and signal, which is important for diagnosing GCS faults.

## `sources/bpf-next/tools/testing/selftests/arm64/gcs/gcs-util.h`
- Purpose: shared syscall numbers, prctl constants, token encodings, and tiny inline assembly helpers for GCS tests.
- Important symbols: `PR_*_SHADOW_STACK_STATUS`, `SHADOW_STACK_SET_{TOKEN,MARKER}`, `GCS_CAP_*`, `get_gcspr()`, `gcsss1()`, `gcsss2()`, `chkfeat_gcs()`.
- Dependencies: included by both nolibc and libc-based GCS tests.
- Integration role: central ABI shim for GCS-specific instructions and constants, similar in importance to `sme-inst.h` for SME.
- Risks/study notes: raw encodings and system-register selections are architecture-critical; `chkfeat_gcs()` uses `hint #0x28` directly, so assembler/toolchain support is bypassed intentionally.

## `sources/bpf-next/tools/testing/selftests/arm64/gcs/gcspushm.S`
- Purpose: minimal binary that enables GCS with push permission and executes `GCSPUSHM`/`GCSPOPM`.
- Important symbols: `_start`, direct prctl setup, raw `sys`/`sysl` instructions.
- Dependencies: raw syscalls only.
- Integration role: instruction smoke test proving push permission gates the push/pop maintenance instructions.
- Risks/study notes: returns `KSFT_SKIP` if permission enablement fails, so failure to configure environment is not treated as a hard test failure.

## `sources/bpf-next/tools/testing/selftests/arm64/gcs/gcsstr.S`
- Purpose: minimal binary that enables GCS with write permission and executes a raw `GCSSTR`.
- Important symbols: `_start`, `GCSPR_EL0`, embedded `.inst 0xd91f1c01`.
- Dependencies: raw syscalls only.
- Integration role: instruction smoke test for explicit GCS store permission.
- Risks/study notes: uses hand-coded instruction encoding rather than mnemonic, so it is another binary-tooling compatibility point.

## `sources/bpf-next/tools/testing/selftests/arm64/gcs/libc-gcs.c`
- Purpose: libc/pthread/harness-based GCS functional tests, including thread inheritance, ptrace access, mapping/pivoting alternate GCS regions, and error cases.
- Important symbols/config: `gcs_recurse()`, `gcs_test_thread()`, `ptrace_read_write`, `map_gcs` fixture variants across sizes/marker/token combinations, `stack_switch`, `stack_overflow`, invalid `map_shadow_stack` and `mprotect` tests.
- Dependencies: pthreads, ptrace, `gcs-util.h`, `kselftest_harness`, HWCAP_GCS.
- Integration role: richest GCS behavioral suite in the subset, covering runtime, mapping ABI, and debugger interaction.
- Risks/study notes: forces GCS on with raw syscall before entering harness because libc may not be GCS-aware; `stack_switch`/`stack_overflow` are especially valuable for understanding cap-token semantics and `GCSPR_EL0` pivot behavior.

## `sources/bpf-next/tools/testing/selftests/arm64/mte/Makefile`
- Purpose: build control for MTE selftests, with compiler capability probing for `-march=armv8.5-a+memtag`.
- Important config: `CFLAGS += -std=gnu99 -I. -pthread`, `SRCS` excludes `mte_common_util.c`, `TEST_GEN_PROGS := $(PROGS)` only when `mte_cc_support == 1`.
- Dependencies: top-level `lib.mk`; GCC probe shell command; `mte_helper.S` and common util are linked into every generated program.
- Integration role: gates compilation on toolchain support, avoiding meaningless build failures on non-MTE-capable compilers.
- Risks/study notes: clang path assumes all supported clang versions understand MTE; that is a policy choice worth revisiting if toolchain support broadens.

## `sources/bpf-next/tools/testing/selftests/arm64/mte/check_buffer_fill.c`
- Purpose: verifies MTE behavior for byte-wise and block-wise buffer writes/copies, including underflow/overflow behavior across sync/async/no-fault modes and initial tag state.
- Important symbols/config: `sizes[]`, `check_buffer_by_byte`, `check_buffer_underflow_by_byte`, `check_buffer_overflow_by_byte`, `check_buffer_by_block`, `check_memory_initial_tags`.
- Dependencies: heavy use of `mte_common_util.h` helpers for allocation, tagging, mode switching, fault capture; `mte_def.h`; `kselftest`.
- Integration role: broad data-path correctness suite for tagged-memory accesses and memory APIs like `memcpy`.
- Risks/study notes: behavior expectations differ carefully between sync and async faults; this file is a good map of intended kernel/userspace semantics, but it relies on global fault context side effects from helper code not shown here.

## `sources/bpf-next/tools/testing/selftests/arm64/mte/check_child_memory.c`
- Purpose: validates MTE tag inheritance and fault behavior across `fork()` for anonymous and file-backed mappings.
- Important symbols/config: `check_child_tag_inheritance`, `check_child_memory_mapping`, `check_child_file_mapping`, `UNDERFLOW`, `OVERFLOW`.
- Dependencies: `mte_common_util.h`, `mte_def.h`, fault handlers for `SIGSEGV` and `SIGBUS`.
- Integration role: child-process inheritance/copy-on-write coverage for tagged memory.
- Risks/study notes: bottom-half test invocations appear inconsistent: several “file memory” cases call `check_child_memory_mapping()` instead of `check_child_file_mapping()`, suggesting copy/paste mistakes in the plan wiring.

## `sources/bpf-next/tools/testing/selftests/arm64/mte/check_gcr_el1_cswitch.c`
- Purpose: stresses `PR_SET/GET_TAGGED_ADDR_CTRL` consistency across thread context switches and many forked processes.
- Important symbols/config: `NUM_ITERATIONS 1024`, `MAX_THREADS 5`, `THREAD_ITERATIONS 1000`, `execute_thread()`, `mte_gcr_fork_test()`.
- Dependencies: pthreads, `prctl(PR_SET/GET_TAGGED_ADDR_CTRL)`, `mte_common_util.h`, `kselftest`.
- Integration role: validates preservation of MTE control register state under concurrent scheduling pressure.
- Risks/study notes: uses `rand()`-derived masks and TCF modes, so failures may be schedule-sensitive; thread join stores return values into `int` slots cast from pointers, which is crude but serviceable in this test context.

## `sources/bpf-next/tools/testing/selftests/arm64/mte/check_hugetlb_options.c`
- Purpose: exercises MTE behavior on `MAP_HUGETLB` mappings, including tag access, `PROT_MTE` preservation, and child inheritance.
- Important symbols/config: hugetlb sysctl helpers, `default_huge_page_size()`, `allocate_hugetlb()/free_hugetlb()`, `check_hugetlb_memory_mapping`, `check_clear_prot_mte_flag`, `check_child_hugetlb_memory_mapping`.
- Dependencies: `/proc/sys/vm/nr_hugepages`, `/proc/meminfo`, MTE helper layer, signal handlers.
- Integration role: validates a non-default memory backend where MTE support can diverge from standard anonymous mappings.
- Risks/study notes: test mutates global hugetlb configuration and needs adequate privilege/system capacity; early skip path explicitly probes whether `PROT_MTE | MAP_HUGETLB` is supported before running the suite.

## `sources/bpf-next/tools/testing/selftests/arm64/mte/check_ksm_options.c`
- Purpose: checks that tagged MTE pages are not merged by KSM after `MADV_MERGEABLE`.
- Important symbols/config: `PATH_KSM`, cached `ksm_sysfs[]`, `mte_ksm_setup/restore`, `mte_ksm_scan`, `check_madvise_options`.
- Dependencies: KSM sysfs knobs, MTE helper layer, `madvise`, signal handlers.
- Integration role: validates interaction between MTE tags and kernel same-page merging.
- Risks/study notes: requires KSM enabled/configurable and mutates global system knobs; pass condition is inverted relative to ordinary KSM success because tagged pages are expected not to merge.
