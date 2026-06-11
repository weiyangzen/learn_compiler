## `sources/llvm-project/clang/test/Driver/ps5-linker.c`
- Purpose: exhaustive PS5 driver regression test for linker command construction under `--target=x86_64-sie-ps5`.
- Important configuration: checks target emulation (`-m elf_x86_64_fbsd`), default PIE, non-PIE `--image-base=0x400000`, PS5-specific `-z`/`--hash-style`/`--eh-frame-hdr` flags, `--build-id=uuid`, default linker scripts, JMC plugin/library flags, sysroot propagation, implicit `-L` ordering, and `--fat-lto-objects`.
- Dependencies: Clang `-###` driver output, `FileCheck`, environment variable `SCE_PROSPERO_SDK_DIR`, temporary directories for SDK layout simulation.
- Integration role: documents PS5 ABI/toolchain policy at the driver boundary, especially CRT/library selection and linker-script defaults for executable/shared/static/relocatable modes.
- Risks: very broad coverage means benign driver formatting/order changes can break many checks; note the visible typoed triples `x64_64-sie-ps5` in sysroot/library-path tests are part of the test text and worth checking against driver behavior if this starts failing.
- Study note: this file is effectively a spec for PS5 link-line policy, not a source program.

## `sources/llvm-project/clang/test/Driver/ps5-pic.c`
- Purpose: validates PS5 compile-time PIC/PIE defaults and override handling in cc1 arguments.
- Important symbols/configuration: `CHECK-PIC2`, `CHECK-PIE2`, `CHECK-NO-PIC`, and diagnostic prefixes assert default PIC codegen, ignored `-fno-pic`/`-fno-pie`, and exceptions for `-mkernel`/`-mcmodel=kernel`.
- Dependencies: `FileCheck` against `-###` output only; no runtime code.
- Integration role: locks PS5’s “always PIC unless kernel-style trump card” rule at the driver/frontend handoff.
- Risks: sensitive to wording of user-facing diagnostics and to precedence rules between relocation model, code model, and PIC flags.
- Study note: unlike link-time PIE defaults in `ps5-linker.c`, this file is about cc1 relocation model selection.

## `sources/llvm-project/clang/test/Driver/ps5-sdk-root.c`
- Purpose: tests PS5 SDK root discovery and warnings for missing `target/include` and `target/lib`.
- Important configuration: warning expectations for `SCE_PROSPERO_SDK_DIR`, `--sysroot`, `-isysroot`, `-nostdinc`, `-nostdlibinc`, and ThinLTO suppression via `-fthinlto-index=`.
- Dependencies: response file `%t.rsp`, environment variable setup, temporary directory trees, `FileCheck`.
- Integration role: defines when the driver should treat SDK layout problems as diagnosable and when user-supplied search-path control suppresses checks.
- Risks: path-existence semantics are platform-sensitive; warning text is part of the contract and can make refactors noisy.
- Study note: the `ISYSTEM` check shows header search and library search are intentionally decoupled.

## `sources/llvm-project/clang/test/Driver/pseudo-probe.c`
- Purpose: verifies driver forwarding for pseudo-probe profiling flags and Darwin `dsymutil` side effects.
- Important configuration: `-fpseudo-probe-for-profiling` should imply `-funique-internal-linkage-names` unless explicitly disabled; on Darwin, either pseudo-probe or `-fdebug-info-for-profiling` should trigger `dsymutil`.
- Dependencies: `FileCheck`, Darwin target triple checks, `-###` driver output.
- Integration role: guards the profiling toolchain contract across frontend flag selection and Darwin post-link debug-info generation.
- Risks: Darwin pipeline checks are brittle if post-link tool invocation policy changes.
- Study note: this file shows a hidden policy edge: pseudo-probe affects naming stability as well as instrumentation.

## `sources/llvm-project/clang/test/Driver/qa_override.c`
- Purpose: tests `CCC_OVERRIDE_OPTIONS`, the driver’s option-rewrite escape hatch.
- Important configuration: `+` adds args, `x` deletes matching args, `^` prefixes, with checks for replacing optimization flags and stripping `-Werror`.
- Dependencies: environment variable `CCC_OVERRIDE_OPTIONS`, `FileCheck`, Darwin target just to make the invocation concrete.
- Integration role: protects a QA/debugging feature that mutates argv before normal driver processing.
- Risks: this is intentionally nonstandard behavior; its textual tracing output is part of the tested interface.
- Study note: useful when tracing mysterious driver behavior because it shows both mutation semantics and emitted audit lines.

## `sources/llvm-project/clang/test/Driver/range-warnings.c`
- Purpose: validates warnings for conflicting options that imply different complex arithmetic ranges.
- Important symbols/configuration: the matrix spans `-ffast-math`, `-f[no-]cx-limited-range`, `-f[no-]cx-fortran-rules`, `-fcomplex-arithmetic=*`, and `-ffp-model=*`, with `NO-OVR-WARN` cases documenting intended non-warnings.
- Dependencies: `FileCheck` against diagnostics from `-###`; no code generation checks.
- Integration role: acts as the warning-policy spec for option precedence around complex multiplication/division semantics.
- Risks: very combinatorial and sensitive to exact diagnostic wording; easy to regress when adjusting option precedence logic.
- Study note: paired with `range.c`; this file covers diagnostics, not final `-complex-range=` emission.

## `sources/llvm-project/clang/test/Driver/range.c`
- Purpose: checks final `-complex-range=` selection for complex arithmetic-related driver flags.
- Important configuration: verifies mapping to `basic`, `improved`, `promoted`, `full`, invalid-value rejection for `-fcomplex-arithmetic=foo`, and last-option-wins behavior in many mixes.
- Dependencies: `FileCheck` on cc1 args and diagnostics.
- Integration role: codifies the non-warning semantic result of the complex-range option system.
- Risks: duplicated scenarios with `range-warnings.c` mean changes often need synchronized updates in both files.
- Study note: `RANGE-NOT` checks confirm some flag combinations intentionally suppress explicit `-complex-range=` output.

## `sources/llvm-project/clang/test/Driver/redundant-args.c`
- Purpose: smoke test that redundant repeated arguments like `-x c -x c` are accepted under `-Werror`.
- Important configuration: minimal invocation with `-fsyntax-only`.
- Dependencies: no `FileCheck`; success/failure alone is the test.
- Integration role: prevents duplicate-arg handling from spuriously producing warnings/errors.
- Risks: narrow coverage; only asserts one representative redundant-arg case.
- Study note: valuable as a guard against warning hygiene regressions rather than functional codegen changes.

## `sources/llvm-project/clang/test/Driver/redzone.c`
- Purpose: verifies `-mred-zone`/`-mno-red-zone` affect emitted LLVM IR function attributes.
- Important symbols/configuration: the only code symbol is `int foo(void)`, used to inspect presence or absence of `noredzone`.
- Dependencies: `grep` on emitted IR rather than `FileCheck`.
- Integration role: ensures driver/frontend option plumbing reaches LLVM IR attributes for x86.
- Risks: grep-based checks are simpler but less structured than `FileCheck`; IR formatting changes could matter.
- Study note: one of the few files here that checks actual IR output rather than `-###` text.

## `sources/llvm-project/clang/test/Driver/reflection-requires-cxx26.cpp`
- Purpose: enforces that `-freflection` is rejected before C++26 mode.
- Important configuration: single negative test with `-std=c++23 -Xclang -freflection`.
- Dependencies: `FileCheck` on one error diagnostic.
- Integration role: front-stops an experimental frontend mode behind the correct language standard gate.
- Risks: entirely diagnostic-string sensitive.
- Study note: no positive C++26 case is present here; this file only guards the reject path.

## `sources/llvm-project/clang/test/Driver/relative-vtables-flag.cpp`
- Purpose: tests target-gated forwarding of `-fexperimental-relative-c++-abi-vtables`.
- Important configuration: enabled only for `aarch64-unknown-fuchsia`; explicitly disabled or absent for Fuchsia with `-fno-...` and for Linux.
- Dependencies: `FileCheck` on `-###` output.
- Integration role: protects ABI-affecting feature gating by target and explicit opt-out.
- Risks: target-default policy changes would require test updates across both allow and deny paths.
- Study note: the file checks only driver flag propagation, not generated ABI artifacts.

## `sources/llvm-project/clang/test/Driver/relax.c`
- Purpose: validates assembler-option forwarding for x86 relax relocations and target-specific rejection.
- Important configuration: accepts `-Wa,--mrelax-relocations=no` on x86, rejects bad values, rejects unsupported targets including AArch64 and Darwin x86.
- Dependencies: `FileCheck` on driver diagnostics and cc1 args.
- Integration role: ensures `-Wa,` option parsing is target-aware and value-validated before assembler handoff.
- Risks: mixes two failure modes: invalid value vs unsupported option/target.
- Study note: this pairs with `relax.s`, which checks assembled relocation output.

## `sources/llvm-project/clang/test/Driver/relax.s`
- Purpose: integrated-assembler test for `--mrelax-relocations=no` and the resulting x86 GOTPCRELX relocation forms.
- Important symbols/configuration: two `movq foo@GOTPCREL(%rip), ...` instructions, one using `%rax`, one `%r16`, with `llvm-readobj -r` checks for `R_X86_64_REX_GOTPCRELX` and `R_X86_64_CODE_4_GOTPCRELX`.
- Dependencies: x86 registered target, integrated assembler, `llvm-readobj`.
- Integration role: ties driver/assembler option acceptance to concrete object-file relocation encoding.
- Risks: relocation mnemonics are low-level ABI details and can fail if assembler lowering changes.
- Study note: good example of a driver test that also verifies binary-tooling-visible output.

## `sources/llvm-project/clang/test/Driver/reloc-model.c`
- Purpose: negative test for invalid `-mrelocation-model` values.
- Important configuration: rejects `tinkywinky`.
- Dependencies: `FileCheck` on a single cc1 error.
- Integration role: guards option-value validation before codegen.
- Risks: none beyond exact error wording.
- Study note: tiny but important because relocation model is ABI-relevant.

## `sources/llvm-project/clang/test/Driver/reloc-section-sym.c`
- Purpose: tests assembler option `--reloc-section-sym=` forwarding, value checking, and target support.
- Important configuration: accepts `internal`/`none`, rejects Darwin target usage and invalid value `x`.
- Dependencies: `FileCheck` on `-###` output and diagnostics.
- Integration role: preserves driver validation for a binary-format-affecting assembler knob.
- Risks: target-support matrix is encoded here and can diverge from backend support if not maintained.
- Study note: multiple `-Wa,` instances are intentionally tested to confirm last-value forwarding.

## `sources/llvm-project/clang/test/Driver/report-stat.c`
- Purpose: verifies `-fproc-stat-report` reporting to stdout and CSV file output.
- Important configuration: one mode prints human-readable timing/memory stats, another writes CSV when given a filename.
- Dependencies: actual compile, `cat`, `FileCheck`, integrated assembler.
- Integration role: locks the driver/tool reporting interface for process statistics.
- Risks: timing/memory fields are pattern-matched numerically, so formatting churn can break tests.
- Study note: useful reference for the exact emitted schema of proc-stat reports.

## `sources/llvm-project/clang/test/Driver/response-file-errs.c`
- Purpose: exercises error handling for response-file expansion failures.
- Important configuration: missing response file stays unexpanded in diagnostics; passing a directory via `@file` yields an open-file error.
- Dependencies: `%S/Inputs` test data, `FileCheck`, system `EISDIR` expansion via `%errc_EISDIR`.
- Integration role: specifies user-visible diagnostics for response-file I/O failure modes.
- Risks: wording is OS-sensitive, especially errno text.
- Study note: distinguishes top-level missing response file from nested missing `@file` inside another response file.

## `sources/llvm-project/clang/test/Driver/response-file-extra-whitespace.c`
- Purpose: ensures response files tolerate DOS line endings and extra whitespace.
- Important configuration: response file splits `-x c` across lines and includes `-DTEST`.
- Dependencies: `printf`-generated file, preprocessing output checked via `FileCheck`.
- Integration role: guards resilient tokenization of response files in normal clang mode.
- Risks: tokenizer changes around CRLF or whitespace normalization would surface here.
- Study note: this is a parsing robustness test, not a driver forwarding test.

## `sources/llvm-project/clang/test/Driver/response-file.c`
- Purpose: tests ordinary short and extremely long response-file handling.
- Important configuration: short response file must not trigger downstream response-file use; long file only needs successful preprocessing of a huge repeated `-DTEST` list.
- Dependencies: generated text via `%python`, preprocessing output, verbose driver logs.
- Integration role: covers both input response-file parsing and the driver’s own decision to spill large downstream argv to response files.
- Risks: the long-file case intentionally avoids checking whether a downstream response file was used because system limits vary.
- Study note: this file treats success under stress as the contract, not exact driver mechanics.

## `sources/llvm-project/clang/test/Driver/retain-comments-from-system-headers.c`
- Purpose: checks forwarding of `-fretain-comments-from-system-headers` to the frontend.
- Important configuration: positive and negative `-###` checks only.
- Dependencies: `FileCheck`.
- Integration role: protects a preprocessing/frontend comment-retention flag from being dropped by the driver.
- Risks: minimal.
- Study note: another pure option-plumbing test.

## `sources/llvm-project/clang/test/Driver/riscv-abi.c`
- Purpose: verifies default and inferred RISC-V target ABI selection across triples, `-march`, `-mabi`, and assembler input.
- Important configuration: checks `ilp32`, `ilp32e`, `ilp32f`, `ilp32d`, `lp64`, `lp64f`, `lp64d`, plus invalid cross-width ABI rejections.
- Dependencies: `FileCheck` on `-target-abi` in `-###` output and on error diagnostics.
- Integration role: defines ABI inference rules that feed assembler, codegen, and linker compatibility.
- Risks: ABI defaults are central and easy to regress when arch parsing or triple defaults change.
- Study note: this file complements `riscv-arch.c`; ABI and ISA selection are tested separately.

## `sources/llvm-project/clang/test/Driver/riscv-arch.c`
- Purpose: large validation suite for RISC-V `-march` parsing, feature expansion, profile-like syntax handling, and diagnostics.
- Important configuration: covers legal RV32/RV64 extension strings, default-feature expansion from `-mabi`, target triple rewriting based on XLEN, extension versioning, experimental extension gating, vector/crypto/Z* families, and many exact failure diagnostics.
- Dependencies: `FileCheck` on `-target-feature`, `-triple`, and parse errors only.
- Integration role: this is a major spec file for the driver’s RISC-V ISA-string parser and its mapping into frontend features.
- Risks: very high maintenance burden because it encodes exact diagnostics and many evolving extension/version rules.
- Study note: when studying RISC-V option semantics in Clang, this is the densest reference in the set.

## `sources/llvm-project/clang/test/Driver/riscv-be.c`
- Purpose: tests experimental big-endian RISC-V target handling.
- Important configuration: warning suppression via `-Wno-riscv-be-experimental`, big-endian Linux dynamic-linker names, and GCC multilib path/layout expectations for BE toolchains.
- Dependencies: registered RISC-V target, multilib input trees, `FileCheck`.
- Integration role: documents how BE triples alter linker emulation, runtime paths, and multilib directory selection.
- Risks: strongly tied to GCC-style SDK layout and exact dynamic-linker names.
- Study note: this is a focused variant of the broader RISC-V toolchain tests, specialized for BE support.

## `sources/llvm-project/clang/test/Driver/riscv-cpus.c`
- Purpose: validates `-mcpu` and `-mtune` mapping for a wide range of RISC-V CPUs/vendors.
- Important configuration: checks emitted `-target-cpu`, `-tune-cpu`, large feature bundles, ABI defaults, alias resolution (`generic`, `rocket`, `native`), and failure on unsupported/mismatched CPUs.
- Dependencies: `FileCheck` on `-###` output; some comments defer full extension lists to other tests.
- Integration role: encodes the CPU database contract exposed by the driver, including default ISA/ABI feature selection.
- Risks: high churn area as new CPUs/extensions are added; exact feature bundles are long and brittle.
- Study note: distinguishes clearly between architectural effect (`-mcpu`) and scheduling-only effect (`-mtune`).

## `sources/llvm-project/clang/test/Driver/riscv-default-build-attributes.s`
- Purpose: checks default emission control for RISC-V ELF build attributes in assembly mode.
- Important configuration: `-mdefault-build-attributes` enables `-riscv-add-build-attributes`, `-mno-default-build-attributes` disables it, and the option is ignored for C/C++.
- Dependencies: `FileCheck` on driver output.
- Integration role: preserves a subtle distinction between assembly assembly-time metadata emission and C/C++ codegen behavior.
- Risks: easy to regress if assembly and C/C++ paths are unified too aggressively.
- Study note: “ignored for C/C++” is explicitly part of the tested contract.

## `sources/llvm-project/clang/test/Driver/riscv-default-features.c`
- Purpose: checks default LLVM IR target features for bare-metal RISC-V 32/64.
- Important symbols/configuration: trivial `foo` function; `FileCheck` looks for `+32bit/+64bit,+a,+c,+i,+m,+relax`.
- Dependencies: emitted LLVM IR rather than `-###`.
- Integration role: validates default backend feature strings when no explicit ISA flags are given.
- Risks: target-feature string ordering/formatting changes can break the test.
- Study note: this confirms bare-metal defaults are `imac + relax`, not the fuller Linux defaults seen elsewhere.

## `sources/llvm-project/clang/test/Driver/riscv-features.c`
- Purpose: tests several driver-managed default/override feature knobs for RISC-V targets.
- Important configuration: default signed-char behavior, `+relax`, `+save-restore`, scalar/vector unaligned-memory features, unwind-table defaults on Linux, Android/Fuchsia default extension sets, and `i` vs `e` base ISA feature toggling.
- Dependencies: `FileCheck` on `-###` output; one `touch`ed object file to cover non-source invocation.
- Integration role: central regression file for default target-feature policy by platform and command-line override.
- Risks: combines many unrelated defaults, so failures may be hard to localize.
- Study note: Android/Fuchsia here intentionally receive richer defaults than bare-metal.

## `sources/llvm-project/clang/test/Driver/riscv-fixed-x-register.c`
- Purpose: verifies each `-ffixed-xN` flag maps to the corresponding `+reserve-xN` target feature.
- Important configuration: exhaustive coverage for `x1` through `x31`, plus combined invocations.
- Dependencies: `FileCheck` on stderr from `-###`.
- Integration role: locks register-reservation option plumbing for the RISC-V backend.
- Risks: extremely repetitive; mostly guards table-driven option-to-feature wiring.
- Study note: there is no `x0` case because reserving the hardwired zero register is not modeled here.

## `sources/llvm-project/clang/test/Driver/riscv-gnutools.c`
- Purpose: tests propagation of selected `-march`/`-mabi` into GNU assembler invocations under `-fno-integrated-as`.
- Important configuration: default ISA/ABI for ELF vs Linux triples, explicit `rv32g`/`rv64g`, and `-mno-relax` pass-through.
- Dependencies: GCC toolchain input trees, `FileCheck`.
- Integration role: verifies driver consistency between frontend ISA decisions and external GNU tool invocation.
- Risks: depends on exact assembler argv shape and toolchain layout.
- Study note: narrower than toolchain tests; this file focuses on assembler argument propagation, not full linking.

## `sources/llvm-project/clang/test/Driver/riscv-march-mcpu-mtune.c`
- Purpose: focused precedence test for `-march`, `-mcpu`, and `-mtune`.
- Important configuration: shows default generic CPU, `-mtune` affecting only tuning, `-march` overriding arch features, `-mcpu` supplying both arch+tuning defaults unless superseded by `-mtune`.
- Dependencies: `FileCheck` on `-###` output.
- Integration role: documents the policy layering among the three most important RISC-V target selectors.
- Risks: easy place for precedence regressions when CPU databases or default-resolution logic change.
- Study note: complements the larger `riscv-cpus.c` by isolating precedence rather than enumerating CPU contents.

## `sources/llvm-project/clang/test/Driver/riscv-mcmodel.c`
- Purpose: checks accepted RISC-V code models and their mapping into backend `-mcmodel=*`.
- Important configuration: `small/medlow -> small`, `medium/medany -> medium`, `large` allowed only on riscv64 and rejected with PIC.
- Dependencies: `FileCheck` on driver output and diagnostics.
- Integration role: protects code-model validation, which affects code/data addressing ABI assumptions.
- Risks: important correctness boundary; `large` + PIC invalidity is explicitly contractual here.
- Study note: aliases (`medlow`, `medany`) are normalized before reaching cc1.

## `sources/llvm-project/clang/test/Driver/riscv-outliner.c`
- Purpose: tests RISC-V machine outliner toggles.
- Important configuration: `-moutline` emits `-mllvm -enable-machine-outliner`; `-mno-outline` forces `-enable-machine-outliner=never`.
- Dependencies: `FileCheck` on `-###`.
- Integration role: ensures driver options map cleanly into late LLVM pass control.
- Risks: relies on a backend pass-control spelling that may change if options are refactored.
- Study note: very small but directly ties user flags to machine-code-size optimization behavior.

## `sources/llvm-project/clang/test/Driver/riscv-profiles.c`
- Purpose: validates RISC-V profile names in `-march=` and their expansion to feature sets.
- Important configuration: covers profiles like `rvi20u32`, `rva20u64`, `rva23s64`, `rvb23*`, experimental `rvm23u32`, addition of extra extensions after `_`, and invalid profile diagnostics.
- Dependencies: `FileCheck` on `-target-feature` output and parse errors.
- Integration role: specifies the driver-facing contract for profile-based ISA selection, which sits above raw extension strings.
- Risks: profiles evolve with spec revisions; this file will churn with standards updates.
- Study note: especially useful for understanding how profiles imply both user-level and supervisor/hypervisor features.

## `sources/llvm-project/clang/test/Driver/riscv-rvv-vector-bits.c`
- Purpose: tests `-mrvv-vector-bits` and the `riscv_rvv_vector_bits` type attribute.
- Important configuration: supported fixed widths map to `-mvscale-min/max`, `scalable` emits no fixed vscale bounds, `zvl` requires vector length info from ISA, and attribute use requires compatible `-mrvv-vector-bits`.
- Dependencies: compile-only diagnostics plus `-###` output, RVV builtin types/attributes visible in source.
- Integration role: bridges driver-level vector-length policy to frontend type validation.
- Risks: sensitive to both target-feature parsing and attribute semantic rules; easy ABI/codegen impact if wrong.
- Study note: this is one of the few files combining driver flags with source-level attribute semantics.

## `sources/llvm-project/clang/test/Driver/riscv-sdata.c`
- Purpose: checks forwarding of `-msmall-data-limit`.
- Important configuration: default is absence of the flag; explicit `8` is passed through as a cc1 pair.
- Dependencies: `FileCheck` on `-###`.
- Integration role: guards a small-data placement knob relevant to code/data access model.
- Risks: minimal.
- Study note: useful as a very direct example of numeric option forwarding.

## `sources/llvm-project/clang/test/Driver/riscv-toolchain-gcc-multilib-reuse.c`
- Purpose: tests multilib directory reuse/compatibility heuristics against a GCC RISC-V ELF SDK.
- Important configuration: `--print-multi-directory` is checked for exact reuse outcomes across varying `-march`/`-mabi`, including cases where extensions like `zfh` or vector crypto still reuse a simpler multilib.
- Dependencies: multilib input tree, `FileCheck`.
- Integration role: codifies how Clang chooses the “closest compatible” GCC multilib rather than demanding exact ISA-string matches.
- Risks: subtle compatibility policy; changes can silently affect link success or library selection.
- Study note: the distinction between exact-match and reuse behavior is the whole point of this file.

## `sources/llvm-project/clang/test/Driver/riscv32-toolchain-extra.c`
- Purpose: tests fallback toolchain discovery for riscv32 when no GCC install is detected.
- Important configuration: symlinked fake driver tree, discovery of `riscv32-unknown-elf-ld`, sysroot include/lib paths, and compiler-rt runtime objects/libraries.
- Dependencies: POSIX symlinks, temporary directory setup, `FileCheck`.
- Integration role: validates “driver-relative” bare-metal toolchain discovery, a key portability path when GCC metadata is absent.
- Risks: filesystem-layout-sensitive and unsupported on Windows by design.
- Study note: contrasts with `riscv32-toolchain.c`, which focuses on GCC-detected layouts.

## `sources/llvm-project/clang/test/Driver/riscv32-toolchain.c`
- Purpose: broad riscv32 toolchain integration test covering GCC trees, multilib Linux/ELF layouts, runtime selection, resource includes, linker relax forwarding, static PIE, and ABI layout in emitted IR.
- Important configuration: checks linker paths, CRT selection, `-L` ordering, `--rtlib` override, builtin include suppression, `--no-relax`, `-static-pie`, and numerous `__alignof`/`sizeof`/calling-convention facts for riscv32 C types.
- Dependencies: several toolchain input trees, `FileCheck`, emitted LLVM IR, environment isolation via empty `PATH`.
- Integration role: acts as a high-value end-to-end contract for the riscv32 driver across preprocessing, compilation, runtime selection, and linking.
- Risks: huge surface area; failures can come from toolchain discovery, ABI lowering, or linker-policy changes.
- Study note: the embedded IR checks make this file both a driver test and a target ABI sanity test.

## `sources/llvm-project/clang/test/Driver/riscv64-toolchain-extra.c`
- Purpose: riscv64 counterpart to the no-GCC fallback-discovery test.
- Important configuration: symlinked driver-relative discovery of linker, headers, sysroot libs, and compiler-rt CRT/builtins for `riscv64-unknown-elf`.
- Dependencies: POSIX symlink support, temporary directory setup, `FileCheck`.
- Integration role: covers the same fallback search path as the riscv32 extra test, but for LP64 bare-metal.
- Risks: same filesystem sensitivity as the riscv32 variant.
- Study note: confirms the fallback logic is width-agnostic except for target-specific paths/artifacts.

## `sources/llvm-project/clang/test/Driver/riscv64-toolchain.c`
- Purpose: broad riscv64 end-to-end toolchain and ABI regression suite.
- Important configuration: GCC/basic tree discovery, multilib Linux/ELF layouts, compiler-rt vs libgcc selection, resource-dir include policy, `--no-relax`, static PIE linker flags, and extensive LP64 alignment/size/calling-convention IR checks.
- Dependencies: multiple input SDK trees, `FileCheck`, emitted LLVM IR, isolated `PATH`.
- Integration role: 64-bit analog of the riscv32 toolchain contract, covering both driver/linker behavior and language ABI exposure.
- Risks: large and cross-cutting; it mixes toolchain search, linker semantics, and target ABI details.
- Study note: the type ABI checks differ materially from riscv32, especially `long`, pointers, `va_list`, and sign/zero extension behavior.

## `sources/llvm-project/clang/test/Driver/ropi-rwpi.c`
- Purpose: tests ARM embedded relocation-model flags `-fropi` and `-frwpi`.
- Important configuration: verifies mapping to `static`, `ropi`, `rwpi`, `ropi-rwpi`; rejects non-ARM targets, PIC/PIE combinations, C++ with ROPI unless `-fallow-unsupported`, and CMSE incompatibilities unless overridden.
- Dependencies: `FileCheck` on `-###` output and diagnostics.
- Integration role: documents driver gating for embedded position-independence modes that affect code/data addressing ABI.
- Risks: several incompatible-flag matrices here are policy-heavy and easy to disturb.
- Study note: notable distinction that RWPI is tolerated for C++ in cases where ROPI is not.

## `sources/llvm-project/clang/test/Driver/rtlib-darwin.c`
- Purpose: checks Darwin runtime-library policy.
- Important configuration: `--rtlib=compiler-rt` and `--rtlib=platform` both resolve to compiler-rt artifacts on Darwin; `--rtlib=libgcc` is rejected.
- Dependencies: explicit `resource_dir` test input, `FileCheck`.
- Integration role: encodes Darwin’s runtime-library contract at the driver level.
- Risks: tiny but important because runtime-lib selection affects linkability and shipped runtimes.
- Study note: this file shows that “platform” is intentionally an alias for compiler-rt on Darwin, not a separate runtime family.
