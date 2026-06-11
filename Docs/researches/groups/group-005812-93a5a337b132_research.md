## `sources/llvm-project/clang/test/Driver/loongarch-mdouble-float.c`
Purpose: verifies LoongArch `-mdouble-float` canonicalizes to FPU64 plus `lp64d`, warns on conflicting `-mfpu`/`-mabi`, and preserves the choice in emitted LLVM IR attributes. Important checks are `CC1` for `+f`, `+d`, `-target-abi lp64d`, `WARN*` for conflict diagnostics, and `IR` for `"target-features"`. Integration role: guards driver-to-cc1 lowering and IR metadata consistency for the double-float preset. Risk: exact warning wording and option precedence are intentionally locked down here.

## `sources/llvm-project/clang/test/Driver/loongarch-mfpu-error.c`
Purpose: negative test for `-mfpu=` value validation on LoongArch. It checks the accepted domain exactly: `64`, `32`, `none`, and `0` as an alias for `none`. Integration role: prevents silent acceptance of unsupported FPU spellings. Risk: diagnostic text is brittle by design.

## `sources/llvm-project/clang/test/Driver/loongarch-mfpu.c`
Purpose: covers direct `-mfpu=` mapping for LoongArch across `64`, `32`, `0`, and `none`, both at cc1 option level and in LLVM IR attributes. Important symbols are `CC1-FPU64/32/0` and `IR-FPU64/32/0`, which encode the expected feature/ABI matrix: `64 -> +f +d lp64d`, `32 -> +f -d lp64f`, `none/0 -> -f -d lp64s`. Integration role: defines the driver’s source of truth for FPU-to-ABI coupling. Study note: `0` and `none` are tested as exact aliases.

## `sources/llvm-project/clang/test/Driver/loongarch-mfrecipe.c`
Purpose: tests boolean `-mfrecipe` / `-mno-frecipe` lowering to `-target-feature +/-frecipe` and IR feature strings. It also checks last-option-wins behavior by mixing both spellings in different orders. Integration role: small feature-toggle regression coverage for a LoongArch backend capability. Risk: only toggling is tested, not feature interactions.

## `sources/llvm-project/clang/test/Driver/loongarch-mlam-bh.c`
Purpose: validates `-mlam-bh` / `-mno-lam-bh` as a pure target-feature toggle. Checks mirror both cc1 arguments and IR `"target-features"` emission, with order-sensitive override coverage. Integration role: keeps the driver/backend contract stable for this architecture extension. Study note: this file follows the common “cc1 + IR + last flag wins” pattern reused across many LoongArch feature tests.

## `sources/llvm-project/clang/test/Driver/loongarch-mlamcas.c`
Purpose: same structure as other LoongArch feature toggles, but for `lamcas`. Important checks are `CC1-LAMCAS`, `CC1-NO-LAMCAS`, and corresponding IR attributes. Integration role: ensures the option is handled only as target-feature plumbing. Risk: no dependency validation is exercised here.

## `sources/llvm-project/clang/test/Driver/loongarch-mlasx-error.c`
Purpose: negative coverage for LASX prerequisites. It checks that LASX requires a 64-bit FPU and also depends on LSX, producing explicit errors when combined with `-msingle-float`, `-msoft-float`, low-width `-mfpu`, or `-mno-lsx`. Integration role: enforces semantic constraints before backend invocation. Risk: message text and prerequisite wording are exact-match sensitive.

## `sources/llvm-project/clang/test/Driver/loongarch-mlasx.c`
Purpose: validates enabling/disabling LASX, including the fact that LASX implies LSX when enabled. Important checks: `CC1-LASX` expects both `+lsx` and `+lasx`; `CC1-LSX` captures the residual LSX state after `-mlasx -mno-lasx`; IR checks mirror this. Integration role: encodes dependency propagation and override rules for vector ISA levels. Study note: `-mno-lasx` removes LASX but does not necessarily clear LSX.

## `sources/llvm-project/clang/test/Driver/loongarch-mld-seq-sa.c`
Purpose: boolean target-feature test for `ld-seq-sa`. It validates cc1 lowering, IR attribute reflection, and last-option-wins behavior. Integration role: lightweight regression coverage for a single feature bit. Risk: no behavioral/codegen effects are exercised beyond metadata.

## `sources/llvm-project/clang/test/Driver/loongarch-mlsx-error.c`
Purpose: negative test proving LSX requires a 64-bit FPU. It rejects `-mlsx` when paired with single/soft float or `-mfpu=32/0/none`. Integration role: guards architectural preconditions early in the driver. Study note: unlike LASX, LSX has only the FPU-width dependency here.

## `sources/llvm-project/clang/test/Driver/loongarch-mlsx.c`
Purpose: validates `-mlsx` / `-mno-lsx` target-feature lowering and interaction with `-mno-lasx`. Checks show `+lsx` when enabled and `-lsx` when disabled, both in cc1 and IR. Integration role: establishes baseline SIMD enablement independent of LASX. Risk: this file intentionally tests option precedence, not emitted instructions.

## `sources/llvm-project/clang/test/Driver/loongarch-mscq.c`
Purpose: tests `-mscq` / `-mno-scq` as a simple feature flag. Important symbols are `CC1-SCQ`, `CC1-NO-SCQ`, `IR-SCQ`, and `IR-NO-SCQ`. Integration role: protects option-to-feature mapping for another LoongArch extension. Study note: the body function is only a compile anchor.

## `sources/llvm-project/clang/test/Driver/loongarch-msimd.c`
Purpose: exercises the higher-level `-msimd=` selector (`none`, `lsx`, `lasx`) against explicit `-mlsx/-mlasx` toggles. It checks many combinations to prove how the selector interacts with prior state: `lasx` implies `lsx`, `lsx` does not imply `lasx`, and `none` clears both only in certain states. Integration role: this is the main policy test for SIMD mode normalization on LoongArch. Risk: dense combinatorics make it sensitive to precedence regressions.

## `sources/llvm-project/clang/test/Driver/loongarch-msingle-float.c`
Purpose: validates the `-msingle-float` preset, which implies `+f`, `-d`, `-lsx`, and ABI `lp64f`, with warnings on conflicting explicit `-mfpu`/`-mabi`. IR checks ensure the same state appears in `"target-features"`. Integration role: codifies preset behavior rather than raw feature toggling. Study note: disabling `lsx` is part of the preset contract here.

## `sources/llvm-project/clang/test/Driver/loongarch-msoft-float.c`
Purpose: validates `-msoft-float` as `-f`, `-d`, `-lsx`, ABI `lp64s`, and warns away conflicting `-mfpu=64` / `-mabi=lp64d`. Important checks span `CC1`, `WARN`, and `IR`. Integration role: establishes the soft-float preset across driver and IR layers. Risk: this couples ABI, FPU, and SIMD defaults, so policy changes would touch several expectations.

## `sources/llvm-project/clang/test/Driver/loongarch-mtune.c`
Purpose: tests `-mtune=` forwarding to `-tune-cpu` and LLVM IR function attributes, and separately verifies that invalid tune CPUs are only rejected during codegen, not at pure `-###` argument rendering time. Important symbols: `CC1ARG`, `IRATTR`, and `ERROR`. Integration role: separates driver forwarding from backend CPU validation. Study note: `generic` and `generic-la64` are treated as unknown target CPUs here.

## `sources/llvm-project/clang/test/Driver/loongarch-munaligned-access.c`
Purpose: covers LoongArch alignment policy flags, mapping `-mstrict-align`/`-mno-strict-align` to `-target-feature -ual/+ual`, plus rejection of unsupported `-munaligned-access` spellings. Integration role: preserves the target-specific public interface while documenting that generic unaligned-access spellings are not accepted. Risk: dual naming (`strict-align` vs `unaligned-access`) is a common source of regressions.

## `sources/llvm-project/clang/test/Driver/loongarch-relax-features.c`
Purpose: checks default and explicit `-mrelax`/`-mno-relax` feature strings in emitted IR for LoongArch32 and LoongArch64. Notably, LA64 defaults include `+d,+f,+lsx,+relax,+ual`, while LA32 is minimal. Integration role: ensures relaxation is represented as a target feature and that default feature sets differ by triple width. Study note: this is IR-only, not `-###`-based.

## `sources/llvm-project/clang/test/Driver/loongarch-toolchain.c`
Purpose: basic toolchain smoke test for LoongArch triples plus linker-path, sysroot, multilib, dynamic-linker, and `-mno-relax` linker flag handling. It depends on staged toolchain inputs under `Inputs/multilib_loongarch_linux_sdk`. Integration role: validates the full driver/toolchain selection path, not just cc1 lowering. Risk: highly environment-shaped, though constrained by synthetic input trees.

## `sources/llvm-project/clang/test/Driver/lto-aix.c`
Purpose: AIX-specific LTO driver test covering plugin library discovery, `-mcpu`/optimization forwarding, `vec-extabi`, debugger tuning, strict dwarf, CSPGO, and integrated-assembler flags. Important symbols are `-bplugin:` and `-bplugin_opt:` options passed to the AIX linker plugin. Integration role: captures the non-ELF LTO contract for AIX/XCOFF. Risk: lots of policy is encoded in exact linker plugin arguments.

## `sources/llvm-project/clang/test/Driver/lto-dwo.c`
Purpose: verifies that `-gsplit-dwarf` causes a DWO output directory to be propagated to the linker/plugin, with naming influenced by default output, `-o`, and `-dumpdir`. It covers both ELF (`-plugin-opt=dwo_dir=...`) and COFF (`/dwodir:...`) spellings. Integration role: ties debug-info directory policy to LTO link actions. Study note: output naming rules are the core subject, not debug generation itself.

## `sources/llvm-project/clang/test/Driver/lto-jobs.c`
Purpose: checks target-specific forwarding of `-flto-jobs=N` to LTO-capable linkers. ELF uses `-plugin-opt=jobs=5`, PS4 uses `-threads=5` in a different option bundle, Darwin gets `-mllvm -threads=...`, and AIX uses `-bplugin_opt:-threads=5`. Integration role: documents that one user flag fans out differently by platform/toolchain. Risk: cross-platform spelling drift is the main failure mode.

## `sources/llvm-project/clang/test/Driver/lto-unit.c`
Purpose: verifies when the driver emits `-flto-unit` for full and thin LTO, including the PS4 `-funified-lto` special case where thin unified LTO suppresses it. Integration role: encodes LTO unit-generation policy at driver level. Study note: this is almost entirely about one flag’s presence/absence matrix.

## `sources/llvm-project/clang/test/Driver/lto.c`
Purpose: broad LTO driver regression suite: phase graph changes, temp-file suffixes, `-emit-llvm` linking rejection, LLVMgold use with bfd/gold, lld non-use of LLVMgold, optimization/debugger/global-isel/time-passes propagation, `-flto=auto/jobserver` normalization, and last-`-flto`-wins semantics. Integration role: central policy test for how Clang switches from native objects to LLVM bitcode and how link-time options are forwarded. Risk: this file is dense and cross-cuts compile, link, and plugin behavior, so it tends to catch broad regressions.

## `sources/llvm-project/clang/test/Driver/m-and-mm.c`
Purpose: tests dependency-file generation for `-M` and `-MM`, especially warning suppression, target naming, and how `-o` affects dependency output when `-MD/-MMD` are or are not present. The embedded `#warning` intentionally proves that `-M/-MM` suppress diagnostics in output. Integration role: preserves makefile dependency semantics in the driver/frontend boundary. Study note: suffix rules for `.d` are explicit here.

## `sources/llvm-project/clang/test/Driver/m68k-features.cpp`
Purpose: validates m68k register reservation flags (`-ffixed-a0` … `-ffixed-d7`) and floating-point feature selection across CPU levels. Important checks map fixed registers to `+reserve-*` target features and floating-point options/CPU defaults to `+isa-68881` or `+isa-68882`. Integration role: keeps frontend flags synchronized with backend feature names. Risk: CPU-default FP behavior is encoded here, not inferred elsewhere.

## `sources/llvm-project/clang/test/Driver/m68k-macros.cpp`
Purpose: checks preprocessor macro definitions for m68k sub-architectures and 68881 availability under different language modes and float settings. Important symbols are `__mc68000*`, `__mc68010*`, etc., GNU compatibility macros, and `__HAVE_68881__`. Integration role: documents the frontend macro contract exposed to source code. Study note: `-dM -E` makes this a pure preprocessor API test.

## `sources/llvm-project/clang/test/Driver/m68k-sub-archs.cpp`
Purpose: verifies aliases like `-mcpu=68000`, `-mcpu=m68000`, uppercase spellings, and short `-m68000` forms all normalize to canonical `-target-cpu` names. Integration role: keeps CLI alias handling stable for m68k sub-arches. Risk: simple but important for user compatibility.

## `sources/llvm-project/clang/test/Driver/macho-embedded.c`
Purpose: tests embedded Mach-O target normalization for ARM Thumb variants, ABI selection (`aapcs` vs `apcs-gnu`), relocation model, and version-min warning/error handling for embedded Apple targets. Integration role: guards a niche but tricky Darwin-target normalization path. Study note: embedded triples are rewritten to `*-apple-unknown-macho` here.

## `sources/llvm-project/clang/test/Driver/macos-apple-silicon-slice-link-libs-darwin-only.cpp`
Purpose: Darwin-host-only regression test showing arm64 macOS slices do not link old `crt1.10.6.o`, while x86_64 still does for the same deployment target. Integration role: preserves architecture-sensitive startup object selection on real Darwin systems. Risk: explicitly gated by `REQUIRES: system-darwin`.

## `sources/llvm-project/clang/test/Driver/macos-apple-silicon-slice-link-libs.cpp`
Purpose: broader startup-object selection matrix for arm64 vs x86_64 macOS targets across executable, bundle, dynamic library, and static link modes, including old deployment targets and Darwin-version aliases. Integration role: documents that Apple Silicon omits legacy startup slices that x86_64 still uses. Study note: this is a linker-library selection test, not codegen.

## `sources/llvm-project/clang/test/Driver/malign_double.c`
Purpose: trivial pass-through check that `-malign-double` survives driver processing. Integration role: prevents accidental dropping of a target-affecting option. Risk: no semantic validation beyond presence.

## `sources/llvm-project/clang/test/Driver/managarm.cpp`
Purpose: validates Managarm toolchain integration for x86_64, aarch64, and riscv64, covering header search paths, dynamic linkers, CRT selection, and library search order for platform/libc++/static/shared cases. It depends on synthetic sysroots and GCC layouts under `Inputs/basic_managarm_tree`. Integration role: full toolchain plumbing test for a non-mainstream OS target. Risk: path expectations are long and exact, but that is the point.

## `sources/llvm-project/clang/test/Driver/masm.c`
Purpose: tests `-masm=intel|att` for x86 C compilation, invalid-value diagnostics, target-specific unused warnings on ARM, and `clang-cl` behavior. Important detail: `clang-cl /FA` gets `-x86-asm-syntax=intel` but not `-inline-asm=intel`. Integration role: locks assembly syntax selection behavior across driver modes. Study note: C/inline-asm handling differs from standalone assembly.

## `sources/llvm-project/clang/test/Driver/masm.s`
Purpose: assembly-source counterpart to `masm.c`, verifying `-masm=` only influences `-x86-asm-syntax` when assembling `.s` files. It also checks invalid argument diagnostics and ARM unused warnings. Integration role: distinguishes assembler input behavior from inline-assembly behavior. Risk: target-conditional warning paths are explicit.

## `sources/llvm-project/clang/test/Driver/matrix.c`
Purpose: confirms `-fenable-matrix` is forwarded into LTO plugin options for AIX and generic ELF, including thin/full LTO and fat/unified LTO variants. Important checks are `-bplugin_opt:-enable-matrix` on AIX and `-plugin-opt=-enable-matrix` elsewhere. Integration role: connects frontend matrix-enable policy to link-time optimization pipelines. Study note: this is link-option forwarding only.

## `sources/llvm-project/clang/test/Driver/mbackchain.c`
Purpose: validates the s390x restriction that `-mpacked-stack` with `-mbackchain` is unsupported under hard-float, but permitted for the kernel-style soft-float build. Integration role: captures a target-specific invalid option combination. Risk: the supported exception is narrow and easy to regress.

## `sources/llvm-project/clang/test/Driver/mbig-obj.c`
Purpose: checks that assembler option `-mbig-obj` is accepted for Windows x86_64 and rejected on Linux, whether passed via `-Wa,` or `-Xassembler`. Integration role: preserves platform gating of COFF-specific assembler features. Study note: success is validated indirectly by absence of an “unused argument” warning.

## `sources/llvm-project/clang/test/Driver/mcmodel.c`
Purpose: cross-target `-mcmodel=` policy test covering accepted values, remappings, invalid values, and incompatibilities such as AArch64 large+PIC and LoongArch extreme+PLT. Important behaviors: AIX `medium` is overridden to `large`, LoongArch uses `normal/medium/extreme` rather than generic small/large names. Integration role: centralizes code-model option validation in the driver. Risk: many target-specific policy branches are encoded in exact diagnostics.

## `sources/llvm-project/clang/test/Driver/mcount.c`
Purpose: validates s390x-only support for `-mnop-mcount` and `-mrecord-mcount`, and rejection on x86_64/aarch64. Integration role: enforces target gating for instrumentation-related machine options. Study note: both flags are expected to pass through together on s390x.

## `sources/llvm-project/clang/test/Driver/mdefault-visibility-export-mapping.c`
Purpose: checks that `-mdefault-visibility-export-mapping=explicit` is accepted on AIX and rejected on Linux. Integration role: preserves a platform-specific visibility/export control surface. Risk: the option name is long and diagnostic matching is exact.

## `sources/llvm-project/clang/test/Driver/mdouble.c`
Purpose: verifies `-mdouble=64` is supported for AVR and rejected for unrelated targets like AArch64. Integration role: simple target-gating test for a machine option. Study note: only option acceptance is checked.

## `sources/llvm-project/clang/test/Driver/memtag-android.c`
Purpose: Android-specific memtag sanitizer driver test covering `memtag`, `memtag-stack`, `memtag-heap`, sync/async modes, linker `-z memtag-*` flags, and the Android memtag note. Important checks distinguish cc1 sanitizer sets from linker flags and validate invalid mode rejection. Integration role: ties sanitizer selection to Android linker semantics. Risk: option fan-out is multi-stage and sensitive to disable/override order.

## `sources/llvm-project/clang/test/Driver/memtag-stack.c`
Purpose: checks that the StackSafety pass meaningfully reports safe allocas only when optimization is enabled for AArch64 memtag-stack builds. `CHECK-NO-SAFETY` ensures no report at `-O0`; `CHECK-SAFETY` expects concrete range info for `foo`. Integration role: validates pass scheduling rather than driver flag plumbing. Study note: `-mllvm -stack-safety-print=1` is the key inspection hook.

## `sources/llvm-project/clang/test/Driver/memtag-stack_lto.c`
Purpose: exercises StackSafety with and without MTE, and with no LTO, full LTO, and thin LTO using `llvm-lto2`. It demonstrates that cross-module optimization improves safety knowledge: without MTE there is no relevant report, with MTE and LTO both local and external uses become safe. Integration role: integration test across clang bitcode emission and `llvm-lto2` whole-program analysis. Risk: depends on precise cross-module visibility setup via `-r` symbol resolution arguments.

## `sources/llvm-project/clang/test/Driver/memtag.c`
Purpose: non-Android memtag sanitizer driver test for GNU/Linux AArch64, parallel to the Android file but without the Android memtag note. It verifies cc1 sanitizer sets, linker `-z memtag-mode=*`, `-z memtag-heap`, `-z memtag-stack`, and invalid mode handling. Integration role: documents the generic ELF memtag contract. Study note: disable-order handling is explicitly tested with `-fno-sanitize=memtag`.

## `sources/llvm-project/clang/test/Driver/mfentry.c`
Purpose: validates `-mfentry` support on s390x and x86, rejection on powerpc64le, and interaction with `-pg`/optimization for frame-pointer policy. Important checks prove that some x86_64 `-pg -mfentry` paths force `-mframe-pointer=all`, while one Linux optimized case allows `none`. Integration role: ties instrumentation mode to frame-pointer requirements. Risk: this is policy-heavy and target-dependent.

## `sources/llvm-project/clang/test/Driver/mfunction-return.c`
Purpose: tests parsing and last-option-wins semantics for `-mfunction-return=` and the invalid bare `-mfunction-return` form. Important accepted values here are `keep` and `thunk-extern`. Integration role: protects command-line parsing and forwarding for return-thunk hardening controls. Study note: this is a driver syntax test, not a mitigation semantics test.

## `sources/llvm-project/clang/test/Driver/mg.c`
Purpose: validates `-M -MG` dependency generation when missing headers and `#embed` payloads are referenced. The checks ensure nonexistent preinclude, textual include, and embed resources appear in dependency output rather than causing hard failure. Integration role: extends dependency-generation coverage to newer source inclusion forms. Risk: depends on preprocessor dependency behavior, not compilation success.

## `sources/llvm-project/clang/test/Driver/mglobal-merge.c`
Purpose: tests `-mglobal-merge` and `-mno-global-merge` lowering into backend `-mllvm` switches on ARM and AArch64, while confirming x86_64 ignores them. Integration role: driver-to-backend plumbing for a code-size optimization knob. Study note: default behavior is checked by absence of any `-global-merge=` argument.

## `sources/llvm-project/clang/test/Driver/miamcu-opt.c`
Purpose: full IAMCU C-mode driver test covering triple rewrite to `i586-intel-elfiamcu`, static linking model, soft float, stack alignment, linker emulation, runtime library set, and invalid combinations (`-m64`, `-dynamic`, non-x86 targets). Integration role: preserves a very specialized embedded x86 toolchain mode. Risk: many implicit defaults are asserted at once.

## `sources/llvm-project/clang/test/Driver/miamcu-opt.cpp`
Purpose: negative test that C++ is unsupported for IAMCU. Integration role: hard-fails an unsupported language/toolchain combination early in the driver. Study note: the diagnostic text is the entire contract here.

## `sources/llvm-project/clang/test/Driver/mingw-auto-import.c`
Purpose: verifies MinGW auto-import defaults and the effect of `-fno-auto-import`. By default, no explicit cc1 or linker flags are added; with `-fno-auto-import`, the driver passes `-fno-auto-import` to cc1 and `--disable-auto-import` to the linker. Integration role: keeps MinGW import semantics stable. Risk: default-vs-explicit distinction is subtle and easy to regress.

## `sources/llvm-project/clang/test/Driver/mingw-cfguard.c`
Purpose: tests MinGW control-flow-guard option mapping from `-mguard=` to cc1 and linker flags. `cf` enables `-cfguard` plus `--guard-cf`, `cf-nochecks` uses `-cfguard-no-checks` plus `--guard-cf`, and `none` adds `--no-guard-cf`. Integration role: Windows security flag plumbing for GNU toolchains. Study note: invalid values are rejected in the driver.

## `sources/llvm-project/clang/test/Driver/mingw-implicit-extension-windows.c`
Purpose: verifies that MinGW links add an implicit `.exe` suffix when `-o` has no extension, but preserve explicit non-`.exe` suffixes. Integration role: output-file naming policy test for Windows GNU targets. Risk: small but user-visible behavior.

## `sources/llvm-project/clang/test/Driver/mingw-libgcc.c`
Purpose: checks MinGW libgcc linkage policy across C vs C++, static vs shared, and `-static-libgcc`. It distinguishes static `-lgcc -lgcc_eh` from dynamic `-lgcc_s -lgcc`, and also tracks `-Bstatic`/`-Bdynamic` placement. Integration role: validates runtime library selection at link time. Study note: this is based on known GCC/MinGW behavior and encodes compatibility expectations.

## `sources/llvm-project/clang/test/Driver/mingw-linker-options.c`
Purpose: ensures MinGW-only linker-style options (`-mwindows`, `-mconsole`, `-mdll`, `-mthreads`) are merely unused during compilation on GNU Windows targets but rejected on MSVC targets. Integration role: target-gating for driver-level linker aliases. Risk: behavior differs between “unused” and “unsupported,” which matters for compatibility.

## `sources/llvm-project/clang/test/Driver/mingw-lto.c`
Purpose: documents that default MinGW `bfd` linking cannot handle LLVM bitcode LTO, but `lld` can, and that `-femulated-tls` is forwarded as an LTO plugin option. Integration role: toolchain capability gating around LTO on Windows GNU. Study note: the positive path is intentionally `-###` only.

## `sources/llvm-project/clang/test/Driver/mingw-msvcrt.c`
Purpose: checks how explicit CRT library requests (`-lmsvcr120`, `-lucrtbase`, `-lucrt`, `-lcrtdll`) affect MinGW link library ordering relative to default `-lmingwex`, `-ladvapi32`, and `-lmsvcrt`. Integration role: documents CRT selection via ordinary `-l` inputs rather than dedicated flags. Risk: order matters for Windows link resolution.

## `sources/llvm-project/clang/test/Driver/mingw-multilib.yaml`
Purpose: YAML multilib configuration fixture plus self-validating RUN lines. The schema defines an exclusive `build-type` group with `debug` and `release` variants, plus an independent `noexcept` variant selected by `-fno-exceptions`; tests cover directory stacking, `-print-multi-directory`, `-print-multi-lib`, and invalid custom flag values. Integration role: exercises Clang’s generic multilib config parser on a MinGW-style tree. Study note: `Flags:` declares the user-visible flag/value domain separately from `Variants:`.

## `sources/llvm-project/clang/test/Driver/mingw-sanitizers.c`
Purpose: verifies MinGW ASan link ordering and runtime thunk requirements for i686 and x86_64, ensuring sanitizer runtimes are inserted before user libraries are reintroduced in the final order. It also checks arch-specific required interceptor symbol names and whole-archive use of the runtime thunk. Integration role: Windows GNU sanitizer link orchestration. Risk: linker order is exact and platform-sensitive.

## `sources/llvm-project/clang/test/Driver/mingw-sysroot.cpp`
Purpose: large sysroot-discovery test for MinGW, covering PATH-based GCC discovery, sysroot inference next to clang, explicit `--sysroot`, `-no-canonical-prefixes`, native-style layouts, arch fallback from x86_64 to i686 under `-m32`, and custom literal triples. Integration role: documents the heuristics the driver uses to find MinGW headers/libraries. Risk: path-resolution policy is intricate, so this is a major compatibility test.

## `sources/llvm-project/clang/test/Driver/mingw-windowsapp.c`
Purpose: checks that explicitly linking `-lwindowsapp` alters MinGW default library ordering while the default path uses `-lmsvcrt`, system libs, and `-lmingw32`. Integration role: lightweight regression around Windows app CRT/library composition. Study note: it is about relative ordering, not presence alone.

## `sources/llvm-project/clang/test/Driver/mingw.cpp`
Purpose: broad MinGW toolchain detection suite across many distro/layout conventions, including include path discovery for libc++/libstdc++, `-municode`, subsystem selection, init-array policy, special linker emulations (`arm64ecpe`, `arm64xpe`, `mipspe`), hotpatching, and `-nolibc`. Integration role: primary compatibility surface test for MinGW sysroots and GNU Windows driver behavior. Risk: very broad coverage means many platform conventions are frozen here.

## `sources/llvm-project/clang/test/Driver/mips-abi.c`
Purpose: comprehensive MIPS ABI and CPU selection test covering defaults, explicit `-mabi=*`, `-march=*`, invalid ABI/CPU diagnostics, triple adjustment, and linker emulation changes. Important checks tie `-target-cpu`, `-target-abi`, rewritten triples, and linker `-m` values together. Integration role: central policy test for MIPS ABI normalization in the driver. Risk: MIPS has many interacting defaults, so this file encodes a large compatibility matrix.

## `sources/llvm-project/clang/test/Driver/mips-abicalls-error.c`
Purpose: negative test that PIC on MIPS requires `-mabicalls`; `-fPIC -mno-abicalls` is rejected. Integration role: enforces a core MIPS ABI rule before assembler/linker stages. Study note: this is a minimal, exact diagnostic test.

## `sources/llvm-project/clang/test/Driver/mips-abicalls-warning.c`
Purpose: warning tests for ignored `-fno-pic`/`-fno-pie` with implicit or explicit `-mabicalls` under N64, plus ignored `-mlong-calls` with implicit/explicit `-mabicalls`. Integration role: documents where the driver degrades to warnings rather than hard errors on MIPS ABI conflicts. Risk: distinction between “implicit usage of -mabicalls” and explicit `-mabicalls` is intentionally preserved in diagnostics.

## `sources/llvm-project/clang/test/Driver/mips-as.c`
Purpose: very broad assembler-invocation test for MIPS when `-fno-integrated-as` is used. It checks CPU/ABI/endianness flags, PIC vs non-PIC handling (`-KPIC`, `-mno-shared`, `-call_nonpic`), aliases, MIPS16/micromips/DSP/MSA/floating-point flag ordering, and many last-option-wins cases. Integration role: validates translation from Clang’s higher-level MIPS options into GNU assembler command lines. Risk: command lines are long and order-sensitive, but this is essential for external assembler compatibility.

## `sources/llvm-project/clang/test/Driver/mips-cpu64abi32.c`
Purpose: focused test that 64-bit MIPS CPUs can still pair with O32 ABI, both by default under some `-march=` choices and explicitly with `-mabi=32`. Integration role: documents mixed-width CPU/ABI legality and normalization. Study note: the file is intentionally narrow compared with `mips-abi.c`.

## `sources/llvm-project/clang/test/Driver/mips-cpus.c`
Purpose: checks that `-mcpu=i6400/i6500` maps to the right `-target-cpu` and also enables related default features like `+msa` and `-noabicalls`. Integration role: validates CPU-name-specific feature bundles. Risk: small but important for vendor CPU presets.

## `sources/llvm-project/clang/test/Driver/mips-cs.cpp`
Purpose: very large toolchain integration suite for a Mentor Graphics MIPS GCC tree, covering C++ include paths, sysroot selection, dynamic linkers, multilib directory selection across endian/float/uClibc/mips16/micromips/nan2008/64-bit variants, and CRT/library search paths. Integration role: full end-to-end MIPS toolchain discovery and multilib resolution test. Risk: it freezes a large amount of tree-layout knowledge and path composition policy.

## `sources/llvm-project/clang/test/Driver/mips-eleb.c`
Purpose: verifies that `-EL`/`-EB` rewrite MIPS triples, assembler flags, and linker emulation modes consistently. Integration role: ensures endianness selection propagates across compile, assemble, and link stages. Study note: the test is about toolchain command lines, not generated code.

## `sources/llvm-project/clang/test/Driver/mips-features.c`
Purpose: exhaustive MIPS feature-option suite covering `abicalls`, gp optimization and related small-data knobs, ISA mode toggles, DSP/MSA/MT/fpxx/fp64/nan/abs, compact branches, xgot, `ldc1/sdc1`, zero-division checks, `-G`, long calls, indirect-jump hazard, CRC/virt/ginv, relax-pic-calls, and strict-align aliases. Integration role: primary driver policy test for MIPS feature toggles and warning behavior. Risk: many options interact with ABI/PIC state, so precedence and implicit-default handling are the main study points.

## `sources/llvm-project/clang/test/Driver/mips-float.c`
Purpose: checks MIPS float-ABI normalization across `-mhard-float`, `-msoft-float`, `-mfloat-abi=*`, `-mdouble-float`, `-msingle-float`, and `-mips16`, including a FreeBSD soft-float default. Important checks tie target features like `+soft-float`/`+single-float` to emitted `-mfloat-abi` values. Integration role: preserves the frontend/backend contract for floating-point calling convention and feature bits on MIPS. Study note: single-float and soft-float are orthogonal in some combinations here.
