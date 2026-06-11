## `sources/binutils-gdb/gdb/terminal.h`
Purpose: public terminal/session interface for GDB tty management. Important symbols: `new_tty_prefork`, `new_tty`, `new_tty_postfork`, inferior state copy/swap helpers, `create_tty_session`, stdin serial init, initial tty snapshot APIs, and `scoped_restore_tty_state` with nullable `serial_ttystate m_ttystate`; dependencies are `serial.h`, `pid_t`, and forward-declared `inferior`. Integration/risk/study: this is the boundary between inferior launch/session code and tty-state preservation; main risks are state lifetime/null save failures and call-order sensitivity around fork/readline/ncurses, plus Win32-only binary mode behind `USE_WIN32API`.

## `sources/binutils-gdb/gdb/test-target.c`
Purpose: defines the selftest-only `target_info` metadata for a mock process target. Important symbols: file-local `test_target_info` and `test_target_ops::info()`; dependency is `test-target.h`, with all code gated by `#if GDB_SELF_TEST`. Integration/risk/study: this is test scaffolding for target-layer unit tests, not production target code; risk is low, but the compile-time guard means tests silently lose this helper if `GDB_SELF_TEST` is off.

## `sources/binutils-gdb/gdb/test-target.h`
Purpose: declares a mock `process_stratum_target` used in GDB selftests. Important symbols: `selftests::test_target_ops`, overrides for `info`, `has_registers`, `has_stack`, `has_memory`, `prepare_to_store`, and `store_registers`; dependency is `process-stratum-target.h` plus `regcache` types from that interface. Integration/risk/study: it advertises full register/stack/memory capability while implementing store paths as no-ops, so tests using it must only validate framework behavior, not real register persistence.

## `sources/binutils-gdb/gdb/testsuite/Makefile.in`
Purpose: generated-template make logic for running the GDB testsuite. Important configuration: `EXPECT`, `RUNTEST`, `RUNTESTFLAGS`, `FORCE_PARALLEL`, `DEFAULT_RACY_ITER`, `RPATH_ENVVAR`, `TESTS`, `CHECK_TARGET`, `DO_RUNTEST`, `build-perf`, `read1/readmore`, and `site.exp` generation; dependencies include DejaGnu/Expect, shell helpers, `analyze-racy-logs.py`, `dg-extract-results.sh`, preload libraries from `lib/read1.c`, and configure substitutions like canonical triplets and tool names. Integration/risk/study: this is the main orchestration layer for serial, parallel, racy, perf, and board-wide test execution; risks are shell/make portability, environment-sensitive parallelism, wildcard expansion edge cases, and reliance on external helper scripts/shared-library preloading.

## `sources/binutils-gdb/gdb/testsuite/aclocal.m4`
Purpose: pulls in local M4 macro sources and defines `AM_CONDITIONAL`. Important symbols: `m4_include(...)` for shared config macros and `AC_DEFUN([AM_CONDITIONAL], ...)` that emits `*_TRUE`/`*_FALSE` substitutions plus a pre-configure sanity check; dependency is Autoconf/M4. Integration/risk/study: this is build-system plumbing supporting `configure.ac`; main risk is macro drift or conditional invocation mistakes, which the embedded `AC_CONFIG_COMMANDS_PRE` check tries to catch.

## `sources/binutils-gdb/gdb/testsuite/analyze-racy-logs.py`
Purpose: post-processes multiple `*.sum` files to report nondeterministic test outcomes. Important symbols: global `files_and_tests`, `ignore_relations = {"PASS": "KFAIL"}`, `sum_matcher`, and functions `parse_sum_line`, `read_sum_files`, `identify_racy_tests`; dependencies are only `re` and `sys`. Integration/risk/study: used by racy make targets when `RACY_ITER` is set; key risks are intentionally narrow parsing (`PASS|FAIL` families only), duplicate testcase-name disambiguation via `<<N>>`, and broad `except Exception` masking missing-state issues.

## `sources/binutils-gdb/gdb/testsuite/configure`
Purpose: generated Autoconf 2.69 script that configures the testsuite build tree. Important visible behavior: canonicalizes build/host/target, handles `--enable-gdbtk`, `--enable-libctf`, `--enable-shared`, probes compiler/tools/headers, computes `RPATH_ENVVAR`, transforms tool names, and emits `Makefile` plus `lib/pdtrace`; dependencies include `config.guess`, `config.sub`, install helpers, shell toolchain, and macro-expanded logic from `configure.ac`. Integration/risk/study: this is generated control-plane code, so edits should target `configure.ac`/M4 sources instead; risks are shell portability, host-dependent probes, and divergence from source templates if regenerated inconsistently.

## `sources/binutils-gdb/gdb/testsuite/configure.ac`
Purpose: source Autoconf recipe for the testsuite configure step. Important configuration: canonical triplets, optional `gdb.gdbtk` subdir, `GCC_ENABLE([libctf])`, shared-library handling via `RPATH_ENVVAR`, `AC_CHECK_HEADERS(pthread.h)`, GNU-host-only `EXTRA_RULES=read1`, program-name transforms, and outputs `lib/pdtrace`/`Makefile`; dependencies are Autoconf plus included GDB macros like `ACX_NONCANONICAL_TARGET` and `GDB_AC_TRANSFORM`. Integration/risk/study: this is the authoritative config source behind the generated `configure`; risks are cross-host branching and macro coupling, so study it alongside `Makefile.in` rather than the expanded script.

## `sources/binutils-gdb/gdb/testsuite/gdb.ada/arraydim/inc.c`
Purpose: supplies a global 3D C array object for Ada/C interoperability tests. Important symbol: `global_3dim_for_gdb_testing[1][2][3]`; no dependencies beyond the C object model. Integration/risk/study: likely used to validate dimension and bound display in mixed-language debugging; risk is minimal, but the test value is purely in type/layout, not runtime behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.ada/bp_c_mixed_case/bar.c`
Purpose: defines a mixed-case C function name for breakpoint-name resolution tests. Important symbol: `MixedCaseFunc`; no other logic or dependencies. Integration/risk/study: useful for checking case handling across Ada/C symbol lookup; the file itself only contributes the symbol, so any specific debug-info scenario must be driven externally.

## `sources/binutils-gdb/gdb/testsuite/gdb.ada/bp_c_mixed_case/qux.c`
Purpose: defines another mixed-case C symbol variant. Important symbol: `NoDebugMixedCaseFunc`; no runtime logic or dependencies. Integration/risk/study: pairs naturally with name-resolution tests, but “NoDebug” is only in the identifier here, so any stripped/no-debug behavior must come from external compile settings.

## `sources/binutils-gdb/gdb/testsuite/gdb.ada/cond_lang/foo.c`
Purpose: small C-side caller for conditional/language-switch tests. Important symbols: external `callme()` and wrapper `c_function()`; dependency is a separately defined `callme`. Integration/risk/study: integration value is cross-language call-stack presence; risk is limited to link-time dependence on the missing external.

## `sources/binutils-gdb/gdb/testsuite/gdb.ada/exception-lto.c`
Purpose: provides C symbols that mimic GNAT exception-related hooks plus extra global-block entries. Important symbols: `f1`..`f4`, `__gnat_debug_raise_exception`, `__gnat_begin_handler_v1`, and `main`; no external dependencies. Integration/risk/study: the comments show the real target is debug-symbol/dictionary behavior, likely under LTO controlled elsewhere; risk is that the file alone does not enforce optimization/link-time conditions.

## `sources/binutils-gdb/gdb/testsuite/gdb.ada/extended-access.c`
Purpose: builds a concrete C layout for Ada extended-access/pointer-to-array debugging. Important symbols: `array_data`, `struct bounds`, `struct extended_access_ptr` with `int (*P_ARRAY)[]`, and initialized global `the_array`; dependencies are plain C layout rules. Integration/risk/study: useful for validating how GDB interprets fat-pointer-like structures and external bounds; main study point is the distinction between array storage and separately carried logical lower/upper bounds.

## `sources/binutils-gdb/gdb/testsuite/gdb.ada/frame_arg_lang/foo.c`
Purpose: breakpoint anchor for frame/language argument tests. Important symbol: `break_me()` returning `0` at `/* STOP */`. Integration/risk/study: no dependencies beyond ordinary C; the value is entirely in a stable source-location marker for debugger scripts.

## `sources/binutils-gdb/gdb/testsuite/gdb.ada/import/inc.c`
Purpose: defines imported-side data/functions for a mixed-language import/export test. Important symbols: extern `exported_var`/`exported_func`, local `imported_var = 42`, and `imported_func()` combining both; dependency is a separately linked provider of the exported symbols. Integration/risk/study: validates symbol import and expression evaluation across language boundaries; main risk is unresolved externals if paired objects are not built correctly.

## `sources/binutils-gdb/gdb/testsuite/gdb.ada/info_auto_lang/some_c.c`
Purpose: contributes C globals/types/procedure for auto-language detection tests. Important symbols: `some_number_in_c`, typedef `some_type_in_c`, `some_struct_in_c`, and `proc_in_c()` with `/* STOP */`; no nontrivial dependencies. Integration/risk/study: designed so GDB can inspect C entities while switching languages automatically; main study point is symbol/type naming rather than behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.ada/info_types.c`
Purpose: simple typed C program for `info types`-style inspection. Important symbols: typedef `new_integer_type`, `do_something(int *)`, and `main` with local `toto`; dependencies are standard C only. Integration/risk/study: useful for testing typedef discovery and type-name retention through a call; risk is minimal because runtime behavior is trivial.

## `sources/binutils-gdb/gdb/testsuite/gdb.ada/lang_switch/foo.c`
Purpose: C-side procedure for language-switching tests. Important symbol: `c_procedure(char *msg)` with a stable `/* STOP */` marker; the argument is unused. Integration/risk/study: only meaningful as a breakpoint and frame-language fixture; potential compiler warnings about unused parameters are the only minor concern.

## `sources/binutils-gdb/gdb/testsuite/gdb.ada/pp-rec-component.py`
Purpose: GDB Python pretty-printer hook for an Ada record type representing time. Important symbols: `TimeTPrinter.to_string()`, selector `time_sniffer(val)`, and registration via `gdb.pretty_printers.append(...)`; dependencies are the embedded GDB Python API plus `time.asctime/gmtime`. Integration/risk/study: this attaches to type tag `pck__time_t` and formats `val["secs"]`; risk is hard-coded type-tag matching and global registration side effects if multiple printers compete.

## `sources/binutils-gdb/gdb/testsuite/gdb.ada/ptype_union.c`
Purpose: supplies union/struct layouts for type-printing tests. Important symbols: unions `a` and `b`, struct `s`, and global `global`; dependencies are standard C data layout rules. Integration/risk/study: useful for verifying `ptype` formatting of nested unions inside structs; risk is negligible because there is no runtime use.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-atomic-inst.c`
Purpose: exercises AArch64 single-stepping over `ldxr/stxr` retry loops and conditional branches. Important symbols: `main`, locals `tmp`, `cond`, `dword`, and two inline-asm blocks ending at label `out`; dependency is AArch64 exclusive-load/store instruction support. Integration/risk/study: this is debugger-step semantics coverage, not algorithmic code; risks are architecture specificity and optimizer sensitivity around inline asm constraints/clobbers.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-brk-patterns.c`
Purpose: emits several `brk` immediates to test breakpoint-pattern decoding. Important symbols: `main` and three `__asm__ volatile ("brk %0")` invocations after an initial `nop`; dependency is AArch64 assembly support. Integration/risk/study: integration role is validating GDB recognition of multiple BRK encodings; risk is fully architecture-specific behavior with no fallback path.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-dbreg-contents.c`
Purpose: self-checking Linux/AArch64 watchpoint setup test using ptrace debug register regsets. Important symbols: `set_watchpoint`, `cleanup`, `child`, macros extracting `dbg_info`/control fields, and `check`; dependencies include Linux `ptrace`, `user_hwdebug_state`, `NT_ARM_HW_WATCH`, signals, wait APIs, and `error(3)`. Integration/risk/study: this validates kernel-exposed watchpoint programming that GDB relies on; key risks are strong Linux/AArch64 ABI coupling, hardware capability variance, and assert-heavy failure behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-fp.c`
Purpose: loads known byte patterns into vector registers `q0` and `q1` for register-inspection tests. Important symbols: `buf0`, `buf1`, `addr`, `val`, and two inline-asm `ldr` sequences; dependency is AArch64 SIMD register support. Integration/risk/study: useful for checking FP/vector register reads after inferior stop; risks are optimizer/register-allocation sensitivity and architecture exclusivity.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-fpmr-core.c`
Purpose: seeds the AArch64 FPMR system register, then crashes to create inspectable state in a core file. Important symbols: `crash_address = 0`, `set_fpmr(uint64_t)`, and deliberate null write; dependency is an assembler/runtime that accepts raw `.inst 0xd51b4440` as `msr fpmr, x0`. Integration/risk/study: role is corefile register preservation for a new architectural register; risk is hardware/toolchain support lag and intentional crash behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-fpmr-sighandler.c`
Purpose: verifies FPMR handling across signal delivery. Important symbols: `set_fpmr`, `handler(int)` resetting FPMR then `exit(0)`, and `main` that unblocks signals, installs `SIGILL`, seeds FPMR, and executes an illegal instruction; dependencies are signals plus the raw FPMR instruction encoding. Integration/risk/study: this targets debugger visibility of system-register state in signal frames; risks are architecture support and libc/kernel signal semantics.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-fpmr.c`
Purpose: bitfield exerciser for the AArch64 FPMR register. Important symbols: enums `FPM_FORMAT`/`FPM_OVERFLOW`, `set_fpmr`, helpers `modify_src1_fmt`, `modify_src2_fmt`, `modify_dst_fmt`, `modify_osm`, `modify_osc`, `modify_lscale`, `modify_nscale`, `modify_lscale2`, and sequential stop comments in `main`; dependency is raw AArch64 `msr fpmr` encoding. Integration/risk/study: this gives GDB known intermediate FPMR values for field decoding; main study note is the exact bit slicing implemented by the helper functions.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-frameptr-vecreg-unwind.c`
Purpose: tests unwinding when frame pointer `x29` is temporarily described as living in vector register `d0`. Important symbols: `test_function`, inline asm using `fmov`, `.cfi_register x29, d0`, `.cfi_restore x29`, and breakpoint call to `dummy`; dependency is AArch64 asm plus DWARF CFI directives understood by the assembler/debugger. Integration/risk/study: this targets unusual unwind metadata paths; risk is assembler/debug-info toolchain sensitivity and dependence on exact CFI emission.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-gcs-core.c`
Purpose: enables Guarded Control Stack, captures `GCSPR_EL0`, then deliberately violates return integrity to test signal/core reporting. Important symbols: `HWCAP_GCS`, shadow-stack `prctl` constants, syscall macro `my_syscall2`, register-read macro `get_gcspr`, `function(unsigned long *gcspr)`, and `main`; dependencies are Linux AArch64 auxv, `prctl`, raw `svc`, and system-register access. Integration/risk/study: this is tightly bound to Linux GCS ABI and tests debugger interpretation of GCS failures; main risks are kernel/hardware availability and the nonstandard “must not return after enabling GCS” control flow.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-gcs-disp-step.c`
Purpose: checks displaced stepping over `bl`/`blr` while GCS is enabled. Important symbols: same GCS feature macros/syscall helpers as above, `function2`, `function_bl`, `function_blr`, and `main`; dependencies are Linux AArch64 GCS plus inline branch instructions. Integration/risk/study: this focuses on keeping guarded and normal call stacks synchronized when GDB emulates displaced instructions; risk is platform specificity and dependence on exact return behavior after branch-and-link.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-gcs-return.c`
Purpose: exercises GDB’s `return`/frame-manipulation behavior in a GCS-enabled process. Important symbols: GCS enablement helpers, `call2`, `call1`, and `main` with break comments; dependencies are Linux AArch64 shadow-stack support. Integration/risk/study: the interesting state is a small call chain under enforced guarded returns; risk is that behavior meaningfully depends on kernel GCS implementation and debugger support, not the trivial C logic.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-gcs-tdesc-without-linux.xml`
Purpose: target-description XML defining AArch64 core registers plus a GCS register without a Linux feature block. Important symbols/configuration: `org.gnu.gdb.aarch64.core` CPSR flags and regs `x0`-`pc`, plus `org.gnu.gdb.aarch64.gcs` reg `gcspr` at regnum `90`; dependency is GDB target-description XML parsing and `gdb-target.dtd`. Integration/risk/study: this isolates register-description logic from OS feature descriptions; risk is regnum/schema mismatch if the consumer expects a different numbering or feature composition.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-gcs-wrong-tdesc.c`
Purpose: trivial executable payload for target-description mismatch tests. Important symbol: `main` printing `"Hello, world!\n"`; dependency is only stdio. Integration/risk/study: the file’s value is not in behavior but in being paired with an intentionally wrong tdesc elsewhere; by itself it carries almost no debugger-specific state.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-gcs.c`
Purpose: broader GCS functional test covering normal returns, signal handling, backtraces through inline/non-inline frames, and GCS exception generation. Important symbols: GCS helpers/macros, global `handler_gcspr`, signal `handler`, `called_from_gdb`, `normal_function0/1/2`, `inline_function1/2`, and `main`; dependencies are Linux AArch64 auxv/prctl/signal APIs plus `mrs GCSPR_EL0`. Integration/risk/study: this is a rich fixture for GDB’s GCS-aware backtrace, signal, and return handling; risks are heavy platform specificity and subtle dependence on inline expansion and explicit `ret` instructions.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-mops-single-step.c`
Purpose: exercises single-stepping across AArch64 MOPS memset/memcpy/memmove instruction triplets. Important symbols: `TEST_STRING`, `BUF_SIZE`, locals `source/dest/p/q/size/zero`, and asm sequences `setp/setm/sete`, `cpyfp/cpyfm/cpyfe`, `cpyp/cpym/cpye` followed by `prfm`; dependency is AArch64 MOPS support. Integration/risk/study: the `prfm` markers are deliberate sentinels for post-sequence PC checks; risk is high architectural specificity and dependence on assembler/kernel support for these newer instructions.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-mops-watchpoint.c`
Purpose: creates aligned buffers and mutates them with MOPS sequences to test watchpoint behavior. Important symbols: aligned arrays `source`, `a`, `b`, `c`, locals `p/q/size/zero`, and memset/memmove/memcpy MOPS asm blocks; dependency is AArch64 MOPS support. Integration/risk/study: integration role is hardware/data watchpoint interaction with macro-operations rather than scalar stores; risks are architecture specificity and exact watchpoint granularity assumptions.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-mte-core.c`
Purpose: populates multiple `PROT_MTE` mappings with allocation tags and then crashes for corefile inspection. Important symbols: `HWCAP2_MTE`, `PROT_MTE`, `PR_SET_TAGGED_ADDR_CTRL` constants, `NMAPS`, `mmap_pointers`, `set_tag`, `set_logical_tag`, `fill_map_with_tags`, and `main`; dependencies are Linux AArch64 MTE auxv/prctl/mmap/mprotect ABI and MTE instructions (`stg`). Integration/risk/study: this is a strong fixture for corefile memory-tag capture across multiple VMAs; risks are kernel/MTE availability and deliberate crash semantics.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-mte.c`
Purpose: basic live-process AArch64 MTE setup with one tagged and one untagged mapping. Important symbols: MTE feature constants, `access_memory`, and `main` performing auxv check, tagged-address ABI enablement, `mmap`, `mprotect(PROT_MTE)`, and one store through `tagged_ptr`; dependencies are Linux AArch64 MTE support. Integration/risk/study: useful for debugger inspection of tagged pointers/mappings during a normal run; risk is that the example does not explicitly manipulate logical/allocation tags, so some deeper MTE behavior must be driven externally.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-non-address-bits.c`
Purpose: minimal pointer fixture for tests about non-address bits in AArch64 pointers. Important symbols: static `long l`, static pointer `l_ptr = &l`, and `main` returning `*l_ptr`. Integration/risk/study: the file itself does not set tagged/high-bit metadata, so its usefulness depends on debugger-side address masking or externally modified pointer state.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-pauth.c`
Purpose: tiny call chain for pointer-authentication-related stepping/backtrace tests. Important symbols: `bar`, `foo`, and `main`, with a stable `break here` comment in `bar`; no explicit PAC instructions appear in the source. Integration/risk/study: this likely relies on compiler-generated PAC prologues/epilogues under external flags, so the main study note is that the source itself is intentionally plain C.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-prologue.c`
Purpose: stress-test prologue analysis with a hand-written function that saves many register classes in varied stack slots. Important symbols: `innerfunc`, extern/asm-defined `excessiveprologue`, and the large inline assembly block with `.gnu.sgstubs`, mixed `stp/str/stur` and matching reloads; dependencies are AArch64 assembler and debugger prologue scanners. Integration/risk/study: this is directly about unwinder/prologue-decoder correctness across scalar and SIMD register saves; risks are assembler syntax dependence and any mismatch between hand-coded frame shape and GDB heuristics.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-pseudo-unwind-asm.S`
Purpose: assembly half of a pseudo-register unwind test focused on `x19`. Important symbols: data `value_callee`/`value_caller`, functions `callee` and `caller`, label `break_here_asm`, and CFI directives describing frame and saved registers; dependencies are AArch64 assembler and DWARF CFI consumers. Integration/risk/study: it provides a known transition of callee-saved register state across frames; risk is complete dependence on correct CFI interpretation.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-pseudo-unwind.c`
Purpose: C harness for the assembly unwind test. Important symbols: extern `caller(void)`, local `break_here_c(uint64_t)`, and `main` receiving the returned value; dependency is the companion assembly file. Integration/risk/study: this supplies a C breakpoint site after the assembly call chain so GDB can inspect recovered state; risk is only link-time coupling to the assembly object.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-sighandler-regs.c`
Purpose: clobbers large sets of GP/FP/SVE registers before and during a signal handler to test signal-frame register preservation. Important symbols: macro families `OVERWRITE_GP_REGS`, `OVERWRITE_FP_REGS`, optional `OVERWRITE_P_REGS`, `handler(int)`, and `main` that triggers `SIGILL` via `.inst 0x06000000`; dependencies are AArch64 SIMD/SVE support and POSIX signals. Integration/risk/study: this is a dense register-state fixture for debugger comparisons between interrupted context and handler context; risks are compile-time variability under `SVE` and strong assembler/hardware coupling.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-sme-core.c`
Purpose: large state-generator for AArch64 SME/SVE/FPSIMD/ZA/ZT0/TPIDR2 corefile testing across many VL/SVL/state combinations. Important symbols: feature/`prctl` constants, state toggles `enable_za/disable_za/enable_sm/disable_sm`, initializers for FPSIMD/ZA/ZT/SVE/TPIDR2, VL/SVL getters/setters, `enable_states`, test-id mappers, and crash-on-null in `main`; dependencies are Linux AArch64 SVE/SME auxv/prctl ABI and many raw instruction encodings. Integration/risk/study: this is the most ABI-heavy fixture in the set and exists to serialize rich architectural state into core files; main risks are hardware/kernel feature variance, raw instruction encoding dependence, and combinatorial state-space complexity.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-sme-regs-available.c`
Purpose: iterates VL/SVL combinations and toggles ZA on/off to test when SME registers are reported available. Important symbols: SVE/SME feature constants, VL/SVL getters/setters, `enable_za`, `disable_za`, `test_id_to_vl`, `test_id_to_svl`, `ID_START`, `ID_END`, and `dummy()` stop points; dependencies are Linux AArch64 SME/SVE `prctl` APIs and compile-time definitions for `ID_START/ID_END`. Integration/risk/study: this is a matrix driver for debugger register-availability logic rather than register contents; risks are external macro dependence and skipping unsupported configurations silently.
