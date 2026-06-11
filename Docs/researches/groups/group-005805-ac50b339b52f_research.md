## `sources/llvm-project/clang/test/Driver/arm-cortex-cpus-1.c`
Purpose: exhaustive ARM driver regression coverage for how `-target`, `-march`, `-mcpu=generic`, `-mthumb`, and endianness map to `-triple` and default `-target-cpu` across ARMv4T through ARMv9.7. Dependencies: `%clang -###` and `FileCheck`; integration role: guards triple canonicalization and default CPU selection in the ARM driver; risks/study: the file is intentionally huge, split for runtime, contains multiple `FIXME`-disabled cases and broad regexes that will break if triple spelling or default CPU policy changes.

## `sources/llvm-project/clang/test/Driver/arm-cortex-cpus-2.c`
Purpose: continuation of ARM CPU/arch mapping tests, focused on feature modifiers (`fp16`, `fp16fml`, `bf16`, `ras`), v8-M baselines, bogus input diagnostics, CPU-to-architecture defaults, mixed-case parsing, and newer Cortex/Neoverse names. Important knobs are `-mcpu=...+feature`, `-march=...+feature`, `-mfpu=crypto-neon-fp-armv8`, and endianness/Thumb variants; risks/study: several checks rely on feature ordering and some patterns look typo-prone or truncated, so edits in feature emission order can cause noisy failures.

## `sources/llvm-project/clang/test/Driver/arm-default-build-attributes.s`
Purpose: verifies when `-mdefault-build-attributes` or `-mno-default-build-attributes` causes `-arm-add-build-attributes` to reach the assembler path. Integration role: distinguishes assembly-only driver behavior from C/C++ codegen, which always emits attributes later; risk is a subtle split between driver-layer and backend-layer ownership.

## `sources/llvm-project/clang/test/Driver/arm-dotprod.c`
Purpose: checks when `+dotprod` is enabled for ARMv8.2/8.3 or certain CPUs and when it is suppressed on targets that default to soft float. Dependencies are `%clang -###` and `FileCheck`; study note: the negative cases explicitly rely on backend disabling because dot-product depends on NEON, so this is not a pure driver-only test.

## `sources/llvm-project/clang/test/Driver/arm-execute-only.c`
Purpose: validates `-mexecute-only`/`-mpure-code` acceptance, incompatibilities, and diagnostics across ARM sub-architectures and assembler mode. Key interactions are with `-mno-movt`, `-fropi`, `-frwpi`, PIC/PIE flags, and Thumb v6-M; risks/study: this is a policy test for mutually exclusive code-model/security flags, so changes in diagnostic wording or supported sub-arch list will ripple here.

## `sources/llvm-project/clang/test/Driver/arm-features.c`
Purpose: exercises explicit ARM extension toggles like `crc`, `crypto`, `dsp`, `sha2`, `aes`, `dotprod`, `bf16`, `i8mm`, and `nosimd`, including dependency propagation to `+neon` and disabling of dependent features. Integration role: validates driver-side feature normalization between `-mcpu` and `-march`; risk is that some warnings and final feature states depend on architecture support tables and dependency resolution order.

## `sources/llvm-project/clang/test/Driver/arm-fix-cortex-a57-aes-1742098.c`
Purpose: confirms that both `-mfix-cortex-a57-aes-1742098` and the aliased `-mfix-cortex-a72-aes-1655431` map to the same `+fix-cortex-a57-aes-1742098` target feature, with explicit on/off and unspecified cases. Study note: comments make clear this only checks driver forwarding, not backend auto-enable for affected CPUs.

## `sources/llvm-project/clang/test/Driver/arm-fixed-r9.c`
Purpose: tiny regression test that `-ffixed-r9` becomes `+reserve-r9`. Integration role: covers one register-reservation knob in the ARM target-feature path; low risk except for feature spelling changes.

## `sources/llvm-project/clang/test/Driver/arm-float-abi-lto.c`
Purpose: verifies that hard-float ABI information survives full and ThinLTO optimization so libcalls such as `fprintf`/`printf` can be optimized to `fwrite`/`putchar` without generating `llvm.trap`. Important symbols are `fn`, `fwrite`, `putchar`, `otherfn`, and macros `CALL_LIB`/`DEFINE_LIB`; dependencies include `%clang`, `llvm-lto2`, and `llvm-dis`; study note: this is an integration test across frontend ABI lowering and LTO call rewriting, not just driver parsing.

## `sources/llvm-project/clang/test/Driver/arm-float-abi-runtime-path.c`
Purpose: checks `-print-runtime-dir` selection for ARM float-ABI runtime directory layouts, including normalization of `armv7l` to `arm` and preservation of `armeb`. Integration role: guards runtime resource lookup logic rather than code generation; risk is target triple normalization drift.

## `sources/llvm-project/clang/test/Driver/arm-float-abi.c`
Purpose: validates target-specific acceptance/rejection of `-mfloat-abi` on Apple iOS/watchOS and Android ARM targets. Key behaviors are hard-float rejection on iOS/Android, soft/softfp acceptance on Android, and watchOS requiring hard float; study note: this is mostly diagnostic policy around triples, not feature emission.

## `sources/llvm-project/clang/test/Driver/arm-fpu-selection.s`
Purpose: ensures assembler inputs for `cortex-r52` receive the expected VFP/NEON-related `-target-feature` set and assemble representative instructions without warnings. Integration role: protects cc1as feature derivation from `-mcpu`; risk is that any backend FPU feature renaming breaks both matching and assembly validity.

## `sources/llvm-project/clang/test/Driver/arm-gnutools.c`
Purpose: confirms that `-fno-integrated-as` on bare-metal ARM still invokes the GNU assembler from a supplied GCC toolchain tree. Integration role: minimal external-toolchain dispatch coverage.

## `sources/llvm-project/clang/test/Driver/arm-hwdiv.c`
Purpose: checks parsing of `-mhwdiv=` and `--mhwdiv` forms into `+hwdiv-arm` and/or `+hwdiv`, including `none`. Study note: this is a pure option-to-feature mapping test; order-independent combined values are explicitly covered.

## `sources/llvm-project/clang/test/Driver/arm-ias-Wa.s`
Purpose: verifies that `-Wa,` assembler options for `-mcpu`, `-mfpu`, `-march`, and `-mhwdiv` are validated, override duplicate compiler options for assembly, and produce the correct cc1as triple/features. Integration role: covers the assembler-option forwarding layer; risk is split semantics between integrated and external assembler paths.

## `sources/llvm-project/clang/test/Driver/arm-implicit-it.s`
Purpose: tests `-mimplicit-it=` forwarding to `-arm-implicit-it=...` and rejection of invalid values. Integration role: simple driver-to-LLVM-option bridge for ARM assembler behavior.

## `sources/llvm-project/clang/test/Driver/arm-long-calls.c`
Purpose: confirms `-mlong-calls` toggles `+long-calls` and that later `-mno-long-calls` clears it. Low-level driver feature toggle regression only.

## `sources/llvm-project/clang/test/Driver/arm-machine-outliner.c`
Purpose: checks that `-moutline` and `-mno-outline` become either direct `-mllvm -enable-machine-outliner...` flags or LTO plugin options under `-flto`. Integration role: links frontend flag parsing to backend/LTO plumbing.

## `sources/llvm-project/clang/test/Driver/arm-matrix-multiply.c`
Purpose: validates `i8mm` enable/disable behavior on both ARM and AArch64 via `-march=...+i8mm` / `+noi8mm`. Study note: this is cross-target feature naming consistency coverage.

## `sources/llvm-project/clang/test/Driver/arm-mfpu.c`
Purpose: large matrix test for `-mfpu`, `-mfloat-abi`, default ABI/feature states, Android defaults, `mfpu=none`, Armv8 crypto FPUs, and MVE interactions. Important configuration is the emitted `-target-feature` set (`vfp*`, `fp-armv8*`, `neon`, `sha2`, `aes`, `fpregs`, `mve`, `mve.fp`); integration role: this is the core regression net for ARM floating-point/NEON feature resolution; risks/study: many checks depend on exact disable cascades and the distinction between soft-float and soft-float-abi.

## `sources/llvm-project/clang/test/Driver/arm-multilibs.c`
Purpose: ensures ARM/Linux sysroot multilib header selection picks the correct `usr/include/<triple>` path for little/big endian and hard/soft float variants. Integration role: toolchain/include-path selection rather than codegen.

## `sources/llvm-project/clang/test/Driver/arm-no-float-regs.c`
Purpose: checks warnings when `-mfloat-abi=hard` or `-mhard-float` is requested on CPUs without FP registers, plus cases where warnings must not appear. Study note: it distinguishes explicit user requests from implied hard-float defaults.

## `sources/llvm-project/clang/test/Driver/arm-no-movt.c`
Purpose: verifies that `+no-movt` is added for `-mkernel` on Apple ARM and explicitly for `-mno-movt`. Integration role: small code-model/ABI default regression test.

## `sources/llvm-project/clang/test/Driver/arm-no-neg-immediates.c`
Purpose: tests that `-mno-neg-immediates` enables `+no-neg-immediates` for both ARM and AArch64, and is absent by default. Cross-target backend knob forwarding only.

## `sources/llvm-project/clang/test/Driver/arm-nofp-disabled-features.c`
Purpose: checks that `-mfloat-abi=soft`, `-mfpu=none`, or `+nofp` disable dependent features such as `dotprod`, `fp16fml`, `bf16`, `mve.fp`, and sometimes `fpregs`. Study note: the file is about negative dependency cleanup when FP capability is removed.

## `sources/llvm-project/clang/test/Driver/arm-nopacbti-disabled-features.c`
Purpose: verifies that `+nopacbti` suppresses `+pacbti` and emits `-pacbti` for Armv8.1-M and `cortex-m85`. Integration role: focused negative feature override test.

## `sources/llvm-project/clang/test/Driver/arm-ras.c`
Purpose: confirms `ras` can be explicitly enabled/disabled and is implied by CPUs like `cortex-a75`/`cortex-a55`. Simple feature-toggle coverage with both `-march` and `-mcpu`.

## `sources/llvm-project/clang/test/Driver/arm-restrict-it.c`
Purpose: checks `-mrestrict-it` and `-mno-restrict-it` mapping to LLVM options `-arm-restrict-it` and `-arm-default-it`. Integration role: ARM codegen policy flag forwarding.

## `sources/llvm-project/clang/test/Driver/arm-sb.c`
Purpose: validates the speculation-barrier `sb` feature on ARM and AArch64, including default absence and explicit disable. Study note: includes a CPU-implied positive case via `cortex-a510`.

## `sources/llvm-project/clang/test/Driver/arm-security-options.c`
Purpose: exercises parsing of `-mbranch-protection=` for M-profile ARM, covering PAC return signing mode, A/B key choice, BTI enforcement, `standard`, invalid combinations, and incompatible architectures. Integration role: maps one compound user option into `-msign-return-address`, `-msign-return-address-key`, and `-mbranch-target-enforce`; risk is high because diagnostics, accepted combinations, and architecture gating are tightly specified.

## `sources/llvm-project/clang/test/Driver/arm-target-as-march-mcpu.s`
Purpose: documents precedence rules between compiler and assembler `-march`/`-mcpu` on assembler vs non-assembler inputs, including last-flag-wins behavior and canonicalization. Integration role: valuable study guide for option ownership across cc1 vs cc1as; risk is that this encodes subtle precedence policy rather than mere syntax.

## `sources/llvm-project/clang/test/Driver/arm-target-as-mimplicit-it.s`
Purpose: equivalent precedence/forwarding test for assembler-side `-mimplicit-it`, via both `-Wa,` and `-Xassembler`, including last-one-wins and invalid value handling. Study note: it also checks the consumed argument is not spuriously warned as unused.

## `sources/llvm-project/clang/test/Driver/arm-target-as-mthumb.s`
Purpose: ensures plain `-mthumb` does not alter assembler triples, but assembler-directed `-Wa,-mthumb` / `-Xassembler -mthumb` does for assembly input only. Integration role: covers mode selection separation between compiler and assembler stages.

## `sources/llvm-project/clang/test/Driver/arm-thread-pointer.c`
Purpose: tests `-mtp=<mode>` for ARM TLS register selection, including explicit hardware modes, `soft`, `auto`, unsupported hardware on M-profile/ARMv5, ARMv6K auto fallback, and assembler-mode relaxation. Important emitted symbols are `+read-tp-tpidrprw`, `+read-tp-tpidrurw`, and `+read-tp-tpidruro`; risk is architecture-specific gating logic and diagnostic text.

## `sources/llvm-project/clang/test/Driver/arm-thumb-only-cores.c`
Purpose: verifies that Thumb-only CPUs/architectures like `cortex-m0` and `armv7m` reject ARM mode requests and still default to Thumb even with `arm` triples. Integration role: guards execution-mode legality checks.

## `sources/llvm-project/clang/test/Driver/arm-toolchain-extra.c`
Purpose: tests bare-metal ARM toolchain discovery when no GCC install is detected, using symlinked trees to find linker, headers, startup objects, and runtime libraries relative to the driver location or sysroot. Dependencies include shell ops, `%S/Inputs/basic_arm_nogcc_tree`, and `-no-canonical-prefixes`; study note: this covers fallback path heuristics, so path normalization changes are risky.

## `sources/llvm-project/clang/test/Driver/arm-toolchain.c`
Purpose: broad bare-metal ARM toolchain integration coverage for linker selection, sysroot/no-sysroot include and library paths, `libgcc` vs `compiler-rt`, `libstdc++` vs `libc++`, `libunwind`, and static PIE startup objects. Integration role: end-to-end driver/link line validation against a synthetic GCC tree; risks/study: highly path-sensitive and sensitive to runtime library policy changes.

## `sources/llvm-project/clang/test/Driver/arm-triple.c`
Purpose: checks `-print-effective-triple` normalization for endianness, hard-float ABI, and Thumb M-profile triples. Integration role: small but important triple synthesis regression test.

## `sources/llvm-project/clang/test/Driver/arm-wchar_t-defaults.c`
Purpose: validates default and overridden `wchar_t` signedness/width across ARM/AArch64 bare-metal, NetBSD, OpenBSD, and Windows targets. Important emitted flags are `-fwchar-type=int`, `-fno-signed-wchar`, and `-fsigned-wchar`; study note: target ABI defaults, not language semantics, are under test.

## `sources/llvm-project/clang/test/Driver/arm-xscale.c`
Purpose: ensures `-mcpu=xscale` is still accepted on an ARM FreeBSD target and forwarded to cc1. Integration role: legacy CPU name compatibility check.

## `sources/llvm-project/clang/test/Driver/arm64-as.s`
Purpose: confirms Apple `arm64` assembler invocations default `-target-cpu` to `apple-a7` (`cyclone`). Small Darwin ARM64 default-CPU regression.

## `sources/llvm-project/clang/test/Driver/arm64-darwinpcs.c`
Purpose: verifies ARM64 Apple iOS uses `-target-abi darwinpcs`. Integration role: ABI selection regression.

## `sources/llvm-project/clang/test/Driver/arm64-markbti.S`
Purpose: checks `-mmark-bti-property` emission of `.note.gnu.property` BTI metadata on AArch64 ELF and warns when a note is already present. Dependencies are `%clang` and `llvm-readobj`; study note: integrates assembler source contents with driver-controlled note synthesis.

## `sources/llvm-project/clang/test/Driver/arm64_32-link.c`
Purpose: validates that `-arch arm64_32` on Darwin produces the `arm64_32-apple-ios8.0.0` cc1 triple and passes `-arch arm64_32` to the linker. Integration role: niche Apple ABI/link-mode coverage.

## `sources/llvm-project/clang/test/Driver/armv7-default-neon.s`
Purpose: ensures Apple and Windows `armv7` assembler targets implicitly enable NEON so a simple NEON instruction assembles cleanly. Integration role: cc1as default feature coverage for platform-specific Armv7 profiles.

## `sources/llvm-project/clang/test/Driver/armv7s-default-vfpv4.s`
Purpose: ensures `armv7s-apple-darwin` assembler targets implicitly enable `+vfp4`, validated with a `vfma` instruction. Small default-feature regression.

## `sources/llvm-project/clang/test/Driver/armv8-crc.c`
Purpose: checks `-mcrc` / `-mnocrc` on `armv8` target feature emission. Integration role: legacy shorthand option coverage for CRC.

## `sources/llvm-project/clang/test/Driver/armv8.1m.main.c`
Purpose: validates Armv8.1-M Mainline feature toggles for `dsp`, `pacbti`, `fp`, `fp.dp`, `mve`, and `mve.fp`, including negative forms and dependency boundaries such as `fp64` presence. Study note: useful map of how these M-profile extension names lower into specific floating-point and MVE target features.

## `sources/llvm-project/clang/test/Driver/armv8.1m.main.s`
Purpose: assembly-level negative coverage showing which instructions must be rejected under `armv8-m.main` and various Armv8.1-M extension subsets. Integration role: complements the previous driver test by verifying that chosen feature sets actually gate instruction acceptance; risk is backend/assembler diagnostic position stability.

## `sources/llvm-project/clang/test/Driver/as-default-dwarf.s`
Purpose: ensures ARM assembly defaults produce usable DWARF CFI/debug-frame metadata and resulting symbols when assembling with `.cfi_sections .debug_frame`. Integration role: assembler debug-info default sanity check.

## `sources/llvm-project/clang/test/Driver/as-dwarf-cie.s`
Purpose: confirms a sane default `.debug_frame` CIE version (`1`) for Darwin x86 cc1as output. Integration role: assembler debug-frame format regression.

## `sources/llvm-project/clang/test/Driver/as-mcpu.c`
Purpose: verifies external assembler CPU substitution aliases, specifically `krait -> cortex-a15` and `kryo -> cortex-a57`, on ARM and AArch64. Study note: this is about GAS-facing compatibility names, not cc1 target CPU naming.

## `sources/llvm-project/clang/test/Driver/as-options.s`
Purpose: broad assembler-option plumbing test for include paths, warning behavior when no assembler stage exists, tolerant forwarding of unsupported `-Wa` flags under external assembly, and DWARF version forwarding with `-g`/`-gdwarf-*`. Integration role: this file defines the contract between driver, integrated assembler, and external GAS; risk is stage-sensitive unused-argument behavior.

## `sources/llvm-project/clang/test/Driver/as-version.s`
Purpose: checks that `-Wa,--version` with integrated assembler prints version info instead of failing. Minimal IAS CLI compatibility coverage.

## `sources/llvm-project/clang/test/Driver/as-warnings.c`
Purpose: validates assembler warning control flags: `--fatal-warnings`, `--no-warn`, `-W` aliasing, and integrated-vs-external assembler behavior. Important source detail is the inline `__asm(".warning");`; study note: the file checks both command-line translation and actual IAS enforcement.

## `sources/llvm-project/clang/test/Driver/asan.c`
Purpose: verifies that `-fsanitize=address`, `kernel-address`, `hwaddress`, and `kernel-hwaddress` inject the expected runtime hooks into emitted LLVM IR across optimization levels and LTO modes. Important symbols are `__asan_init`, `__asan_*load4_noabort`, `__hwasan_init`, and `__hwasan_tls`; integration role: sanitizer frontend instrumentation smoke test.

## `sources/llvm-project/clang/test/Driver/ast.c`
Purpose: checks driver phase graphs for `-emit-ast` and compiling `.ast` inputs, including equivalent `clang-cl` behavior. Integration role: phase-construction regression test; study note: comments call out an unresolved limitation around AST language metadata.

## `sources/llvm-project/clang/test/Driver/at_file.c`
Purpose: tests response-file (`@file`) parsing under default quoting rules, including UTF-16LE input, escaping, quoting, macros, and path handling. Integration role: command-line parser coverage rather than driver semantics.

## `sources/llvm-project/clang/test/Driver/at_file_missing.c`
Purpose: ensures arguments beginning with `@` are preserved literally when not response files, while actual `@file` arguments are still expanded. Integration role: protects response-file parsing boundaries; includes AIX-specific linker-path formatting.

## `sources/llvm-project/clang/test/Driver/at_file_win.c`
Purpose: Windows-quoting counterpart to `at_file.c`, validating `--rsp-quoting=windows` behavior for quotes, backslashes, macros, and path strings. Study note: useful when touching response-file lexing differences between POSIX and Windows modes.

## `sources/llvm-project/clang/test/Driver/attr-availability-erroneous-diags.c`
Purpose: regression test that availability diagnostics for `__attribute__((availability(...)))` stay specific and do not emit bogus “unknown” text. Important symbol is unavailable function `f0`.

## `sources/llvm-project/clang/test/Driver/attr-availability-fuchsia.c`
Purpose: checks `-ffuchsia-api-level` forwarding, macro definition via `__Fuchsia_API_level__`, and invalid non-integral input diagnostics on both Fuchsia and non-Fuchsia targets. Integration role: frontend target-version propagation and preprocessor contract test.

## `sources/llvm-project/clang/test/Driver/autocomplete.c`
Purpose: large API test for `--autocomplete`, covering flag-name completion, value completion, cc1-only option exposure rules, empty results for file-valued options, and comma-separated parsing. Integration role: user-facing shell-completion protocol coverage; risk is very high churn if option inventories or help texts change.

## `sources/llvm-project/clang/test/Driver/autolink_integrated_as.c`
Purpose: verifies that `-no-integrated-as` disables autolinking by passing `-fno-autolink` on Darwin. Integration role: small interaction check between assembler mode and frontend linkage metadata generation.
