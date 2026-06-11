## `sources/llvm-project/clang/test/Driver/mips-mti.cpp`
- Purpose: exhaustive driver regression test for the MTI MIPS GCC/sysroot layout. It verifies that Clang chooses the right C++ include roots, sysroot, dynamic linker, crt objects, and `-L` search paths for many ABI/endianness/libc/NaN/microMIPS combinations.
- Important configuration: the matrix varies `--target`, `-EB/-EL`, `-mhard-float/-msoft-float`, `-mabi=32/n32/64`, `-muclibc`, `-mnan=2008`, and `-mmicromips`. FileCheck prefixes encode the expected variant directory names like `mips-r2-hard`, `mipsel-r2-soft`, `micromipsel-r2-hard-nan2008-uclibc`.
- Dependencies/integration: depends on `%S/Inputs/mips_mti_tree` matching the MTI toolchain layout; exercises Clang driver logic that maps target features to multilib/sysroot subdirectories and dynamic linker names.
- Risks/study notes: high fragility by design. Small driver changes in path synthesis, linker naming, or multilib ordering will break many checks. Good file to study the naming scheme Clang expects from this vendor toolchain.

## `sources/llvm-project/clang/test/Driver/mips-reduced-toolchain.cpp`
- Purpose: checks Debian “reduced” MIPS sysroots where only O32 exists.
- Important configuration: runs for `mips-linux-gnu` and `mipsel-linux-gnu`, expecting `crtbegin.o` and `-L` paths under `usr/lib/gcc/<triple>/4.7`, `usr/lib/<triple>`, `lib`, and `usr/lib`.
- Dependencies/integration: tied to `%S/Inputs/debian_reduced_mips_tree`; validates fallback driver behavior when the toolchain is not full multilib.
- Risks/study notes: narrow coverage intentionally. If driver starts probing n32/n64 here, this test should catch regressions in reduced-toolchain handling.

## `sources/llvm-project/clang/test/Driver/mlong-double-128.c`
- Purpose: verifies forwarding and validation of `-mlong-double-128`.
- Important symbols/configuration: accepted on several PowerPC, x86, and musl/freebsd targets; last-option-wins behavior is checked with `-mlong-double-80`/`-128`; rejected on `aarch64`.
- Dependencies/integration: pure driver option parsing; no source semantics beyond `-###` output and diagnostics.
- Risks/study notes: useful for understanding target-gated FP ABI flags and precedence rules between conflicting long-double-width options.

## `sources/llvm-project/clang/test/Driver/mlong-double-64.c`
- Purpose: same pattern as above, but for `-mlong-double-64`.
- Important configuration: accepted on PowerPC, i686, x86_64; rejected on `aarch64`; check is simply that `-mlong-double-64` reaches cc1.
- Dependencies/integration: driver-only validation of target support.
- Risks/study notes: minimal but important to keep option gating separate from `-mlong-double-128`.

## `sources/llvm-project/clang/test/Driver/mmapsyms.c`
- Purpose: tests AArch64 alternative mapping symbol support exposed through `-Wa,-mmapsyms=...`.
- Important configuration: `implicit` should become `-mmapsyms=implicit` for `-cc1`/`-cc1as`; adding a later `default` disables it. LTO mode should translate to `-plugin-opt=-implicit-mapsyms`. Unsupported on Darwin arm64 and x86_64.
- Dependencies/integration: covers assembler-option parsing, target gating, and LTO plugin-option bridging.
- Risks/study notes: this is a driver/plumbing test, not an assembler semantic test. The “last one wins” behavior is important.

## `sources/llvm-project/clang/test/Driver/module-file-direct-deps.c`
- Purpose: validates `-fmodule-file-deps` forms and legacy mappings.
- Important configuration: explicit `direct`, `all`, `none`; legacy `-fmodule-file-deps` maps to `all`; `-fno-module-file-deps` suppresses emission.
- Dependencies/integration: tied to dependency-file generation flags `-MMD -MF`; checks what reaches cc1.
- Risks/study notes: useful reference for flag migration behavior and for proving the legacy booleans still canonicalize correctly.

## `sources/llvm-project/clang/test/Driver/modulemap-allow-subdirectory-search.c`
- Purpose: tests Darwin-specific defaulting of module map subdirectory search based on SDK version.
- Important configuration: with macOS 15 SDK on Apple target, driver adds `-fno-modulemap-allow-subdirectory-search`; older SDK, non-Darwin target, or explicit override keep searching enabled.
- Dependencies/integration: uses `split-file` to create fake SDKs with `SDKSettings.json`; exercises driver logic that parses SDK metadata.
- Risks/study notes: behavior depends on SDK version discovery, not deployment target alone. The embedded JSON is part of the test surface.

## `sources/llvm-project/clang/test/Driver/modules-driver-both-modules-types.cpp`
- Purpose: integration test for `-fmodules-driver` when both Clang modules and standard C++20 named modules participate in one build graph.
- Important symbols/configuration: `root` is a Clang module from `module.modulemap`; `A`, `A:part1`, and `A:part1_impl` are C++ modules. Checks both dependency remarks and final `-cc1` scheduling with explicit `-fmodule-file=` edges and `-fno-implicit-modules`.
- Dependencies/integration: exercises the driver’s dependency scan, graph construction, and explicit build ordering across two module systems.
- Risks/study notes: comment notes unsupported direction: importing a standard C++20 module into a Clang module. This file is about the supported mixed direction only.

## `sources/llvm-project/clang/test/Driver/modules-driver-clang-modules-only.cpp`
- Purpose: validates `-fmodules-driver` for a pure Clang-modules dependency graph.
- Important symbols/configuration: modulemap defines `root`, `direct1`, `direct2`, `transitive1`, `transitive2`; checks import remarks and topologically sorted `-emit-module` cc1 invocations with explicit `-fmodule-file=` edges.
- Dependencies/integration: uses missing include guards intentionally to make the modules path materially different from textual inclusion.
- Risks/study notes: good example of how the driver eliminates implicit module builds and emits an explicit build DAG.

## `sources/llvm-project/clang/test/Driver/modules-driver-cxx-modules-only.cpp`
- Purpose: validates `-fmodules-driver` for standard C++20 modules only.
- Important symbols/configuration: named modules `A`, `A:part1`, `A:part1_impl`, `B`; checks remarks and cc1 command ordering. `A` imports both `A:part1` and `B`, and `main` imports `A` and `B`.
- Dependencies/integration: exercises named-module dependency scanning without Clang modulemaps.
- Risks/study notes: shows that implementation units (`A-part1-impl.cppm`) still get explicit module outputs and edges in the driver pipeline.

## `sources/llvm-project/clang/test/Driver/modules-driver-dep-graph-stdlib-modules.cpp`
- Purpose: tests on-demand discovery of standard-library module manifests and inclusion of system modules in the dependency graph.
- Important symbols/configuration: fake `libc++.modules.json` marks `std`, `std.compat`, `core`, `unused` as `"is-std-library": true`; graph should include only modules actually imported, including `std -> std.compat`.
- Dependencies/integration: requires fake runtime libs so Clang can discover the manifest relative to libc++; uses `-resource-dir` to point discovery at the synthetic tree.
- Risks/study notes: proves system modules are scanned lazily. `unused` staying absent is the key regression check.

## `sources/llvm-project/clang/test/Driver/modules-driver-dep-graph.cpp`
- Purpose: checks full dependency graph printing for a mixed graph without system inputs.
- Important symbols/configuration: graph contains Clang modules (`root`, `direct1`, `direct2`, `transitive1`, `transitive2`) and named modules (`A`, `A:B`, `A:C`, `B`) plus `main.cpp`. Checks node labeling and exact edge structure.
- Dependencies/integration: requires `-fmodules`, `-fmodules-driver`, and a modulemap; explicitly expects a remark that standard modules manifest was not found.
- Risks/study notes: hashes for Clang-module nodes are part of the graph identity, while named modules use filename/module-name/triple identities.

## `sources/llvm-project/clang/test/Driver/modules-driver-dep-scan-diagnostics.cpp`
- Purpose: verifies that diagnostics collected during dependency scanning survive serialization and are reported with correct source locations.
- Important symbols/configuration: `a.h` includes missing `doesnotexist.h`; expected fatal error location is line 6, column 30 in the header, followed by top-level “failed to perform dependency scan”.
- Dependencies/integration: covers diagnostic transport from scan phase back to the driver.
- Risks/study notes: location fidelity is the real point, not just that an error occurs.

## `sources/llvm-project/clang/test/Driver/modules-driver-duplicate-named-module.cpp`
- Purpose: ensures `-fmodules-driver` rejects ambiguous duplicate named-module definitions.
- Important configuration: both `A1.cppm` and `A2.cppm` declare `export module A;`.
- Dependencies/integration: pure scan/graph validation before build scheduling.
- Risks/study notes: useful guard against silently picking one definition and producing nondeterministic builds.

## `sources/llvm-project/clang/test/Driver/modules-driver-filetype-mismatch.cpp`
- Purpose: enforces that module declarations only appear in inputs typed as C++ modules.
- Important configuration: source declares `export module M;` but is compiled as `-x c++`; driver should reject and suggest `.cppm` or `-x c++module`.
- Dependencies/integration: catches mismatch before normal compile flow.
- Risks/study notes: this is a file-typing rule, not a language-parse rule.

## `sources/llvm-project/clang/test/Driver/modules-driver-import-std.cpp`
- Purpose: verifies `-fmodules-driver` can discover and use standard-library modules from a manifest and report module-import remarks.
- Important symbols/configuration: fake `libc++.modules.json` provides `std` and `std.compat`; `main.cpp` imports both. Checks remarks for direct import and nested `std` import into `std.compat`.
- Dependencies/integration: discovery depends on fake `libc++.so/.a`, `-resource-dir`, and `--sysroot`.
- Risks/study notes: small but critical end-to-end proof that manifest discovery and import wiring work in a real compile, not just `-###`.

## `sources/llvm-project/clang/test/Driver/modules-driver-incompatible-options.cpp`
- Purpose: tests a hard incompatibility diagnostic.
- Important configuration: `-fmodules-driver` with `-fno-modules-reduced-bmi` must error.
- Dependencies/integration: option conflict is checked at driver level.
- Risks/study notes: useful marker for current feature limitations in the modules driver.

## `sources/llvm-project/clang/test/Driver/modules-driver-malformed-manifest.cpp`
- Purpose: verifies malformed standard-modules manifests fail with a parse error after discovery.
- Important configuration: fake `libc++.modules.json` contains invalid JSON text in `modules`.
- Dependencies/integration: expects a remark naming the manifest path, then a JSON parse failure with byte/line info.
- Risks/study notes: distinguishes “manifest not found” from “manifest found but invalid”, which matters for diagnostics quality.

## `sources/llvm-project/clang/test/Driver/modules-driver-manifest-input-args.cpp`
- Purpose: checks per-entry manifest argument adjustment for standard-library module sources.
- Important symbols/configuration: manifest `local-arguments.system-include-directories` should become `-internal-isystem`; standard-library module cc1 command should also get `-Wno-reserved-module-identifier`.
- Dependencies/integration: only applies to manifest-sourced module inputs, not user source `main.cpp`.
- Risks/study notes: good reference for the policy boundary between standard-library module builds and normal TUs.

## `sources/llvm-project/clang/test/Driver/modules-driver-manifest-not-found.cpp`
- Purpose: checks the remark emitted when no standard-library modules manifest can be discovered.
- Important configuration: `-nostdlib` plus `-fmodules-driver -Rmodules-driver` should print a specific “manifest file not found” remark.
- Dependencies/integration: driver diagnostics only.
- Risks/study notes: important baseline for tests that intentionally run without libc++/libstdc++ manifests.

## `sources/llvm-project/clang/test/Driver/modules-fprebuilt-mdoule-path.cpp`
- Purpose: verifies `-fprebuilt-module-path=.` is accepted for C++20-and-later modes and is not warned as unused.
- Important configuration: runs under `c++2a`, `c++20`, `c++23`, `c++latest`.
- Dependencies/integration: driver option forwarding check.
- Risks/study notes: filename has a typo (`mdoule`), but the test content is straightforward.

## `sources/llvm-project/clang/test/Driver/modules-print-library-module-manifest-path.cpp`
- Purpose: tests `-print-library-module-manifest-path` across libc++, libstdc++, Linux-style and macOS-style layouts, and `-nostdlib`.
- Important configuration: manifest should print only when matching runtime library files are discoverable; uses separate FileCheck files embedded via split sections.
- Dependencies/integration: tightly coupled to library-search heuristics relative to `-resource-dir` and target triple.
- Risks/study notes: this is a discovery-path test, so alternative valid paths are tolerated in one check (`libcxx-no-shared-lib.cpp`).

## `sources/llvm-project/clang/test/Driver/modules-skip-odr-check-in-gmf.cpp`
- Purpose: verifies default enabling of `-fskip-odr-check-in-gmf` and how the negative spelling behaves.
- Important configuration: plain `-std=c++20` emits the flag; driver-level `-fno-skip-odr-check-in-gmf` is unused; only `-Xclang -fno-skip-odr-check-in-gmf` reaches cc1 and overrides.
- Dependencies/integration: documents a frontend-only knob with limited driver support.
- Risks/study notes: useful example of a flag accepted only through `-Xclang`.

## `sources/llvm-project/clang/test/Driver/modules.cpp`
- Purpose: broad regression test for C++20 module driver flows: precompile to `.pcm`, compile `.pcm` to object, consume prebuilt PCM, combined compile+precompile, and implicit `.cppm` typing.
- Important symbols/configuration: `foo.cpp` defines `export module foo;`, `foo_impl.cpp` is an implementation unit. Checks `-emit-module-interface`, `-x pcm`, `-fmodule-file=foo=...`, and `-fmodule-output=` behavior.
- Dependencies/integration: exercises normal driver staging rather than `-fmodules-driver`.
- Risks/study notes: specifically checks that `--precompile` alone does not synthesize `-fmodule-output=` unless requested.

## `sources/llvm-project/clang/test/Driver/montavista-gcc-toolchain.c`
- Purpose: verifies detection of a MontaVista GCC toolchain for libgcc/header search.
- Important configuration: `--target=i686-montavista-linux`, `--gcc-toolchain=.../usr`, `-rtlib=platform`, and `-print-libgcc-file-name`.
- Dependencies/integration: depends on `%S/Inputs/montavista_i686_tree/usr`.
- Risks/study notes: small but useful vendor-specific probe test.

## `sources/llvm-project/clang/test/Driver/mprefer-vector-width.c`
- Purpose: validates accepted and rejected values for `-mprefer-vector-width`.
- Important configuration: accepted `none` and numeric `128`; rejected `one`, `128.5`, `-128`.
- Dependencies/integration: driver option parser only.
- Risks/study notes: this file proves strict value parsing rather than semantic backend behavior.

## `sources/llvm-project/clang/test/Driver/mrecip.c`
- Purpose: extensive parser test for `-mrecip`.
- Important symbols/configuration: covers shorthand `-mrecip` -> `all`, recognized tokens (`div`, `sqrt`, `vec-*`, `*f/*d/*h`), negation with `!`, optional refinement counts `:N`, and numerous invalid combinations.
- Dependencies/integration: driver/frontend option validation.
- Risks/study notes: good grammar reference for this flag; invalid cases mainly target duplicate/conflicting specifiers.

## `sources/llvm-project/clang/test/Driver/ms-anonymous-structs.c`
- Purpose: verifies explicit and implicit control of `-fms-anonymous-structs` on AIX targets.
- Important configuration: direct enable/disable, implied enable via `-fms-extensions` or `-fms-compatibility`, and last-option-wins precedence.
- Dependencies/integration: Windows/MS compatibility options influence cc1 flags even on non-Windows target.
- Risks/study notes: absence checks matter here; default should emit neither enable nor disable flag.

## `sources/llvm-project/clang/test/Driver/ms-bitfields.c`
- Purpose: tests `-mms-bitfields` / `-mno-ms-bitfields` mapping to layout-compatibility flags.
- Important configuration: explicit flags should produce `-fms-layout-compatibility=microsoft` or `=itanium`; default targets emit neither explicit mode.
- Dependencies/integration: driver mapping only.
- Risks/study notes: default behavior is target-defined; the test intentionally checks only that no forced compatibility flag is emitted by default.

## `sources/llvm-project/clang/test/Driver/ms-define-stdc.c`
- Purpose: verifies MSVC-style `/Zc:__STDC__-` in `clang-cl` and rejects nonexistent GNU-style negative flag.
- Important configuration: `/Zc:__STDC__-` is ignored with “argument unused”; `-fno-ms-define-stdc` is an unknown argument.
- Dependencies/integration: mixes `clang-cl` and `clang` frontends to confirm spelling boundaries.
- Risks/study notes: this is mostly a command-line compatibility test, not macro-semantics coverage.

## `sources/llvm-project/clang/test/Driver/msan.c`
- Purpose: checks MemorySanitizer and KernelMemorySanitizer instrumentation presence across targets and optimization levels.
- Important configuration: emitted LLVM IR must reference `@__msan_`; with optimizations the stack `alloca` pattern changes, so checks distinguish `CHECK0` from optimized `CHECK`.
- Dependencies/integration: backend/IR generation rather than `-###`; also covers LTO and ThinLTO paths.
- Risks/study notes: architecture coverage is broad, but the core assertion is only that instrumentation remains present.

## `sources/llvm-project/clang/test/Driver/msc-version.c`
- Purpose: validates parsing and lowering of MS compatibility version flags.
- Important symbols/configuration: `-fms-compatibility-version=` formats populate `_MSC_VER`, `_MSC_FULL_VER`, `_MSC_BUILD`; `-fmsc-version` is converted to compatibility-version spelling; using both is rejected.
- Dependencies/integration: driver option normalization plus preprocessor macro emission on Windows targets.
- Risks/study notes: build/patch components beyond `_MSC_FULL_VER` precision are intentionally truncated in the macro mapping.

## `sources/llvm-project/clang/test/Driver/msp430-char.c`
- Purpose: checks MSP430 default `char` signedness.
- Important configuration: expects `-fno-signed-char` on `-triple msp430`.
- Dependencies/integration: target default frontend option.
- Risks/study notes: tiny but ABI-relevant.

## `sources/llvm-project/clang/test/Driver/msp430-hwmult.c`
- Purpose: validates `-mhwmult=` parsing, feature selection, and warnings for MSP430.
- Important configuration: `auto`, `none`, `16bit`, `32bit`, `f5series`; emits `+/-hwmult16`, `+/-hwmult32`, `+/-hwmultf5`. Warnings cover missing MCU, unsupported MCU, and mismatched MCU capability.
- Dependencies/integration: driver consults device knowledge from `-mmcu`.
- Risks/study notes: this is both option parsing and policy logic; warning text is part of the contract.

## `sources/llvm-project/clang/test/Driver/msp430-mmcu.c`
- Purpose: checks MSP430 MCU name handling.
- Important configuration: supported `-mmcu=` values define target macros like `__MSP430C111__` and select linker scripts `-Tmsp430c111.ld`; unsupported or generic names error.
- Dependencies/integration: affects both cc1 predefines and linker invocation.
- Risks/study notes: good reference for how device names flow through compile and link stages.

## `sources/llvm-project/clang/test/Driver/msp430-toolchain.c`
- Purpose: comprehensive MSP430 toolchain regression suite covering includes, linker selection, startup/runtime objects, library groups, simulator mode, linker scripts, `-nostdlib`-family options, stack protector libs, exceptions multilib, and hardware-multiply library selection.
- Important symbols/configuration: checks `msp430-elf-ld`, include path under `msp430-elf/include`, default `--gc-sections`, `crt0.o`/`crtbegin*_eh`/`crtend*`, `-lmul_*`, `-lc`, `-lcrt`, `-lnosys`, `-lsim`, `-lssp*`, plus behavior under `-rtlib=libgcc` vs `compiler-rt`.
- Dependencies/integration: depends on `%S/Inputs/basic_msp430_tree` layout or `--gcc-toolchain`; this is a major driver/toolchain integration test.
- Risks/study notes: many negative checks protect against accidental library pollution. This file is the MSP430 driver behavior map.

## `sources/llvm-project/clang/test/Driver/msse2avx.c`
- Purpose: verifies `-msse2avx` forwarding to the assembler for x86_64 and rejection on aarch64.
- Important configuration: accepted via both `-Wa,` and explicit assembler mode.
- Dependencies/integration: assembler-option parsing with target gating.
- Risks/study notes: narrow flag-plumbing test.

## `sources/llvm-project/clang/test/Driver/msvc-compiler-rt.c`
- Purpose: tests runtime-library selection on MSVC targets.
- Important configuration: `--rtlib=compiler-rt` should link Clang builtins; `--rtlib=platform` suppresses them; `--rtlib=libgcc` is rejected.
- Dependencies/integration: Windows/MSVC-specific runtime policy in the driver.
- Risks/study notes: confirms that MSVC platform does not accept GNU libgcc fallback.

## `sources/llvm-project/clang/test/Driver/msvc-link.c`
- Purpose: broad coverage of `link.exe`/`lld-link` command construction on MSVC targets.
- Important configuration: checks default libs, `/Brepro`, DLL mode, `/vfsoverlay`, ARM64EC/ARM64X `-machine:` selection, debug-driven linker choice (`link.exe` vs `lld-link`), and diagnostics for unsupported `-marm64x` on Linux.
- Dependencies/integration: ties together target triple, `clang-cl` spelling compatibility, and linker-driver selection.
- Risks/study notes: several paths are Windows-target specific but tested via `-###`; useful for hybrid-arch and debug-format routing logic.

## `sources/llvm-project/clang/test/Driver/msvc-static-rtti.cpp`
- Purpose: checks static RTTI library macro handling on MSVC when RTTI is disabled.
- Important configuration: `-fno-rtti` implies `-D_HAS_STATIC_RTTI=0`; `-frtti` should not.
- Dependencies/integration: compile-command macro injection only.
- Risks/study notes: minimal but ABI/library-compat relevant.

## `sources/llvm-project/clang/test/Driver/msvc-triple.c`
- Purpose: validates how MSVC version information appears in the target triple.
- Important configuration: explicit `--target=...-msvc19`, `-fms-compatibility-version=19`, `-elf` environment preservation, and default version behavior.
- Dependencies/integration: affects emitted LLVM IR target triple.
- Risks/study notes: this is about triple normalization, not macro emission.

## `sources/llvm-project/clang/test/Driver/msvc_forward.c`
- Purpose: checks library-name forwarding on Windows targets.
- Important configuration: `-loldnames -lkernel32.lib -luser32.lib` should normalize to `oldnames.lib`, `kernel32.lib`, `user32.lib` without doubling `.lib`.
- Dependencies/integration: linker argument canonicalization.
- Risks/study notes: avoids a common Windows-specific name mangling pitfall.

## `sources/llvm-project/clang/test/Driver/mtargetos-darwin.c`
- Purpose: validates `-mtargetos=` parsing into Darwin triples and incompatibility with other OS-version options.
- Important configuration: maps `macos11`, `ios14`, `ios14-simulator`, `ios14-macabi`, `tvos14`, `watchos7.1`, `visionos1` to specific triples; rejects mixing with `-target` or `-miphoneos-version-min`, invalid OS names, and missing versions.
- Dependencies/integration: Darwin-only target parsing.
- Risks/study notes: explicit version formatting to three components is part of the expected output.

## `sources/llvm-project/clang/test/Driver/munaligned-access-unused.c`
- Purpose: ensures unsupported alignment-access flags error on x86_64 instead of being silently ignored.
- Important configuration: rejects `-munaligned-access`, `-mno-unaligned-access`, `-mstrict-align`, `-mno-strict-align`.
- Dependencies/integration: target-gated option validation.
- Risks/study notes: confirms these are treated as unsupported, not merely unused.

## `sources/llvm-project/clang/test/Driver/native-llvm.c`
- Purpose: checks `-flto` link-time behavior on targets without native LLVM bitcode linker support.
- Important configuration: `x86_64-unknown-unknown` should error when linking with `-flto`; `arm-none-eabi` should not.
- Dependencies/integration: exercises `HasNativeLLVMSupport()` policy in the driver.
- Risks/study notes: distinguishes unsupported host-linker flow from embedded-toolchain cases.

## `sources/llvm-project/clang/test/Driver/netbsd.c`
- Purpose: large NetBSD C driver regression suite covering linker mode (`static`, `pie`, `shared`, `-r`), many architecture-specific triples, assembler flags, startup files, dynamic linker, include paths, threading macros, secure-plt, unwind tables, and `--no-relax` on RISC-V.
- Important symbols/configuration: per-arch expectations for `crt*.o`, linker emulations (`armelf_nbsd_eabi`, `elf64lriscv`, etc.), assembler options (`-mcpu`, `-Av9`, `-EB/-EL`, `--be8`), and `-internal-externc-isystem /usr/include`.
- Dependencies/integration: depends on `%S/Inputs/basic_netbsd_tree`; this is a primary OS toolchain coverage file.
- Risks/study notes: very broad and brittle by intent. Best study reference for NetBSD driver policy across architectures.

## `sources/llvm-project/clang/test/Driver/netbsd.cpp`
- Purpose: C++ analogue of the NetBSD suite, focused on C++ runtime/include behavior.
- Important configuration: checks `-lc++ -lm -lc` across many NetBSD targets, static variants, include path injection for libc++ and libstdc++, and sysroot handling with/without trailing slash.
- Dependencies/integration: tied to `basic_netbsd_tree` and `basic_netbsd_libcxx_tree`.
- Risks/study notes: complements `netbsd.c`; use both to understand C vs C++ link differences.

## `sources/llvm-project/clang/test/Driver/new-infallible.cpp`
- Purpose: checks last-option-wins behavior for `-fnew-infallible`.
- Important configuration: enabled only when final spelling is positive.
- Dependencies/integration: simple cc1 flag forwarding.
- Risks/study notes: tiny precedence test.

## `sources/llvm-project/clang/test/Driver/no-action.c`
- Purpose: verifies target-specific options become “unused during compilation” warnings when no compile/link action is selected.
- Important configuration: empty `-mcpu=` and `-march=` on AArch64 and x86_64 with `--verbose` and `-###`.
- Dependencies/integration: driver argument-claiming behavior.
- Risks/study notes: guards against spurious hard errors in no-action invocations.

## `sources/llvm-project/clang/test/Driver/no-canonical-prefixes.c`
- Purpose: tests `-no-canonical-prefixes` vs `-canonical-prefixes` using symlinked `clang`.
- Important configuration: canonical mode resolves InstalledDir and executable path to the real binary; non-canonical mode preserves `.` and `test-clang`.
- Dependencies/integration: depends on symlink behavior; unsupported on Windows.
- Risks/study notes: option precedence is explicitly tested with alternating flags.

## `sources/llvm-project/clang/test/Driver/no-color.c`
- Purpose: checks `NO_COLOR` environment variable interaction with diagnostic color flags.
- Important configuration: defined non-empty `NO_COLOR` disables auto-color unless explicitly overridden by `-fcolor-diagnostics` or `-fdiagnostics-color=always`; empty `NO_COLOR=` falls back to auto.
- Dependencies/integration: environment-sensitive driver behavior.
- Risks/study notes: this is about command-line emission, not terminal rendering.

## `sources/llvm-project/clang/test/Driver/no-common.c`
- Purpose: validates default non-`-fcommon` behavior and last-option precedence.
- Important configuration: default and explicit `-fno-common` emit no `-fcommon`; trailing `-fcommon` restores it.
- Dependencies/integration: frontend option forwarding for Itanium ABI triples.
- Risks/study notes: concise regression for the post-GCC10 default model.

## `sources/llvm-project/clang/test/Driver/no-integrated-as-win.c`
- Purpose: checks external-assembler availability on Windows-family targets.
- Important configuration: pure Win32 target errors because no external assembler exists; MinGW target allows `-no-integrated-as` and ensures source name is not duplicated in assembler invocation.
- Dependencies/integration: platform-specific assembler tool selection.
- Risks/study notes: subtle command-shape test for MinGW pipeline staging.

## `sources/llvm-project/clang/test/Driver/no-integrated-as.c`
- Purpose: general `-no-integrated-as` regression test.
- Important configuration: i386 accepts and forwards `-no-integrated-as`; default and `-integrated-as` do not. PS5 must error because no external assembler is available, even without `-c`.
- Dependencies/integration: assembler tool availability and flag precedence.
- Risks/study notes: covers an old crash case on PS5.

## `sources/llvm-project/clang/test/Driver/no-integrated-as.s`
- Purpose: assembly-source version of the previous test.
- Important configuration: with `-no-integrated-as -c`, output should reference the `.s` file name; XFAIL on Windows MSVC and PS5.
- Dependencies/integration: ensures assembly inputs take the external assembler path.
- Risks/study notes: very small filename-presence check.

## `sources/llvm-project/clang/test/Driver/no-integrated-cpp.c`
- Purpose: checks multi-stage pipeline construction for `-no-integrated-cpp`.
- Important configuration: source vs preprocessed input, `-save-temps`, `-emit-llvm`, and resulting transitions through `.i`, `.bc`, `.s`, and assembler stages.
- Dependencies/integration: driver phase planning and temp naming.
- Risks/study notes: good reference for how Clang decomposes preprocessing when asked not to integrate it.

## `sources/llvm-project/clang/test/Driver/no-knr-functions.c`
- Purpose: ensures old K&R-function mode cannot be re-enabled and that the accepted spelling is only `-fno-knr-functions`.
- Important configuration: `-fknr-functions` and doubled-negative `-fno-no-knr-functions` are unknown; `-fno-knr-functions` is accepted and not warned unused.
- Dependencies/integration: option surface validation only.
- Risks/study notes: this is a command-line contract test, not a language behavior test.

## `sources/llvm-project/clang/test/Driver/nodefaultlib.c`
- Purpose: verifies `-nodefaultlibs` suppresses default runtime/C/C++ libraries while retaining crt objects.
- Important configuration: Linux C link should keep `crtbegin/crtend` but drop `-lgcc`, `-lc`; C++ case with `-nostdlib++` ensures user `-lstdc++` is preserved and not rewritten to default stdlib.
- Dependencies/integration: linker line construction.
- Risks/study notes: good distinction between startup objects and default libraries.

## `sources/llvm-project/clang/test/Driver/noexecstack.c`
- Purpose: checks assembler flag `-Wa,--noexecstack` maps to cc1’s `-mnoexecstack` under integrated assembler.
- Important configuration: i686 Linux target, `-integrated-as`.
- Dependencies/integration: assembler-flag plumbing.
- Risks/study notes: single-flag forwarding test.

## `sources/llvm-project/clang/test/Driver/nolibc.c`
- Purpose: verifies `-nolibc` suppresses libc while keeping libgcc and crt objects.
- Important configuration: expects `crtbegin`, `-lgcc`, no `-lc`, then `crtend`.
- Dependencies/integration: linker line pruning behavior.
- Risks/study notes: narrower than `-nostdlib`; runtime support remains.

## `sources/llvm-project/clang/test/Driver/noprofilelib.c`
- Purpose: ensures `-noprofilelib` suppresses profile runtime linkage.
- Important configuration: covers both `-fprofile-generate` and `-fprofile-instr-generate`; checks absence of `clang_rt.profile`.
- Dependencies/integration: profiling runtime selection.
- Risks/study notes: negative-only check.

## `sources/llvm-project/clang/test/Driver/nostdincxx.cpp`
- Purpose: validates that standard C++ include suppression flags actually remove `<vector>`.
- Important configuration: `-nostdinc`, `-nostdinc++`, `-nostdlibinc`; also checks these options are claimed, not warned unused, on unknown GNU and RISC-V ELF targets.
- Dependencies/integration: include-path construction for C++.
- Risks/study notes: unsupported on MSVC/PS4/PS5 because their C and C++ headers are colocated.

## `sources/llvm-project/clang/test/Driver/nostdlib.c`
- Purpose: broad regression coverage for `-nostdlib` and related argument-claiming behavior.
- Important configuration: no `--start-group`; on Linux and MSVC, `--rtlib=compiler-rt` becomes unused when `-nostdlib` is present; also ensures `-nostartfiles` and `-nostdlib` together do not produce unused-argument warnings.
- Dependencies/integration: link-line suppression policy across platforms.
- Risks/study notes: distinguishes unused-argument diagnostics from actual linker behavior.

## `sources/llvm-project/clang/test/Driver/nostdlibinc.c`
- Purpose: checks `-nostdlibinc` still allows Clang builtin headers but hides system C headers.
- Important configuration: `__has_include("stddef.h")` must succeed; `stdlib.h` must not.
- Dependencies/integration: include-path partitioning between builtin and system headers.
- Risks/study notes: precise semantic difference between `-nostdlibinc` and broader include suppression flags.

## `sources/llvm-project/clang/test/Driver/nostdlibxx.cpp`
- Purpose: verifies `-nostdlib++` suppresses default C++ runtime libraries but keeps C/math libs and preserves explicit user `-lstdc++`.
- Important configuration: checks absence of `-lstdc++`/`-lc++` by default, presence of `-lm`, and no rewrite of explicit `-lstdc++` under `-stdlib=libc++`.
- Dependencies/integration: C++ linker-line construction.
- Risks/study notes: complements `nodefaultlib.c` for C++-specific behavior.

## `sources/llvm-project/clang/test/Driver/notypecheck.s`
- Purpose: WebAssembly assembler test for `-Wa,--no-type-check`.
- Important configuration: assembler should receive `-mno-type-check`; without it, assembly should fail with a stack type mismatch.
- Dependencies/integration: targets `wasm32-unknown-unknown`; requires WebAssembly backend.
- Risks/study notes: unlike many files here, this one also checks real assembler semantics, not just `-###`.

## `sources/llvm-project/clang/test/Driver/nvlink-wrapper.c`
- Purpose: tests `clang-nvlink-wrapper` archive resolution, LTO flow, nvlink argument forwarding/filtering, and pass-manager debug support.
- Important symbols/configuration: synthetic objects/archives define `x/y/z/w` and weak refs; `--assume-device-object` drives cubin extraction; checks that only needed archive members are linked, `-u z` forces extraction, LTO runs `ptxas`, `--cuda-path` is filtered, `-plugin` is ignored.
- Dependencies/integration: exercises standalone wrapper behavior around `nvlink`, `ptxas`, and LLVM archive scanning.
- Risks/study notes: the static archive resolution rules, especially weak-symbol non-extraction, are the core logic under test.

## `sources/llvm-project/clang/test/Driver/nvptx-cuda-system-arch.c`
- Purpose: validates CUDA architecture autodetection via external `nvptx-arch` helper.
- Important configuration: failure/empty-output diagnostics for `--offload-arch=native`, successful detection of `sm_70`, `-march=native` on NVPTX target, multiple-GPU warning choosing first architecture, and malformed `CLANG_TOOLCHAIN_PROGRAM_TIMEOUT`.
- Dependencies/integration: depends on copied helper scripts under `%t`; covers both legacy and new offload drivers.
- Risks/study notes: good reference for how “native GPU arch” detection fails and how diagnostics advise explicit `--offload-arch`.

## `sources/llvm-project/clang/test/Driver/nvptx-multilib.yaml`
- Purpose: tests YAML-driven multilib selection for NVPTX targets.
- Important configuration: defines exclusive `build-type` group with `debug`/`release`, plus an orthogonal `noexcept` variant. Checks directory selection, stacking of multiple variant dirs, `-print-multi-directory`, `-print-multi-lib`, and invalid custom-flag rejection.
- Dependencies/integration: exercises generic multilib machinery using `--multi-lib-config`.
- Risks/study notes: this is configuration-source coverage, not code; the YAML schema elements (`Groups`, `Variants`, `Flags`) are the main study surface.

## `sources/llvm-project/clang/test/Driver/offload-Xarch.c`
- Purpose: validates `-Xarch_*` forwarding for CUDA, HIP, and OpenMP offload targets.
- Important configuration: ensures duplicated forwarded options appear once per relevant tool invocation, target-specific arch routing works (`sm_52` vs `sm_60`), and device linker libraries can be passed with `-Xarch_amdgcn` / `-Xoffload-linker-*`.
- Dependencies/integration: spans CUDA/HIP/OpenMP driver plumbing and binding generation.
- Risks/study notes: useful reference for the difference between `-Xarch_host`, `-Xarch_device`, target-family selectors, and specific offload-arch selectors.

## `sources/llvm-project/clang/test/Driver/offload-packager.c`
- Purpose: tests `llvm-offload-binary` packaging and extraction of offload images, including extraction from raw package files, ELF objects, LLVM bitcode, and archives.
- Important configuration: packages multiple OpenMP/HIP images across NVPTX and AMDGPU archs; checks extracted payload equality and auto-generated filenames.
- Dependencies/integration: uses `-fembed-offload-object=` to embed package data into host objects/bitcode.
- Risks/study notes: the archive case proves extraction can reconstitute an archive from embedded payloads, which is ABI-tooling relevant.

## `sources/llvm-project/clang/test/Driver/offload-target.c`
- Purpose: validates `--offload-targets=` target deduction for SYCL, HIP, CUDA, and OpenMP.
- Important configuration: expects bindings for `spirv64`, `amdgcn-amd-amdhsa`, `nvptx64-nvidia-cuda`, and `spirv64-amd-amdhsa`; OpenMP case shows two device families in one compile.
- Dependencies/integration: binding-generation test only.
- Risks/study notes: concise map of how offload-target spellings resolve to device toolchains.

## `sources/llvm-project/clang/test/Driver/offloading-interoperability.c`
- Purpose: ensures CUDA device compilations do not inherit host OpenMP flags in mixed CUDA+OpenMP builds.
- Important configuration: device `-cc1` for `nvptx64-nvidia-cuda` must not contain `-fopenmp`; host `powerpc64le` compile and link should.
- Dependencies/integration: cross-feature isolation test between CUDA offload and OpenMP host compilation.
- Risks/study notes: guards against accidental flag leakage across offload toolchains.

## `sources/llvm-project/clang/test/Driver/ohos.c`
- Purpose: very broad OHOS/LiteOS driver suite covering toolchain defaults, linker and runtime selection, sanitizers, xray, LTO/ThinLTO plugin opts, multilib selection, profile runtime, pthread handling, and target-specific max page size.
- Important configuration: validates musl dynamic linker names, `Scrt1.o`/`crti.o`/`clang_rt.crtbegin.o`, builtins runtime paths, `-pie` defaults, static/shared/relocatable modes, runtime rejection of `libgcc`, sanitizer and xray runtime archives, multilib directory naming (`a7_soft`, `a7_softfp_neon-vfpv4`, etc.), and `-z max-page-size`.
- Dependencies/integration: depends on `%S/Inputs/ohos_native_tree`; this is the main OHOS C driver contract.
- Risks/study notes: dense and highly integration-focused. Multilib and sanitizer path assertions are especially brittle but valuable.

## `sources/llvm-project/clang/test/Driver/ohos.cpp`
- Purpose: C++ companion to the OHOS suite, focusing on C++ runtime linking and multilib behavior.
- Important configuration: checks `-lc++`, `-lm`, `-lc`, static-libstdc++ handling, fully static link adding `-lc++abi` and `-lunwind`, rejection of `-stdlib=libstdc++`, and the same ARM multilib directory selection as the C test.
- Dependencies/integration: shares the OHOS synthetic tree and multilib layout assumptions.
- Risks/study notes: complements `ohos.c`; use both for complete runtime/link behavior.

## `sources/llvm-project/clang/test/Driver/omit-rtti-component-flag.cpp`
- Purpose: checks forwarding of frontend-only experimental flag `-fexperimental-omit-vtable-rtti`.
- Important configuration: with `-fno-rtti`, `-Xclang -fexperimental-omit-vtable-rtti` should reach cc1; `-Xclang -fno-experimental-omit-vtable-rtti` should suppress it.
- Dependencies/integration: relies on `-Xclang` passthrough.
- Risks/study notes: option is intentionally experimental and not exposed as a normal driver flag.

## `sources/llvm-project/clang/test/Driver/omit-rtti-component-without-no-rtti.cpp`
- Purpose: enforces that experimental omit-vtable-RTTI mode is only legal when RTTI is disabled.
- Important configuration: any final `-frtti` with the experimental positive flag errors; negative override clears the error.
- Dependencies/integration: frontend option validation through the driver.
- Risks/study notes: typo in diagnostic text (`call only be used`) is part of the checked output.

## `sources/llvm-project/clang/test/Driver/openacc-no-cir.c`
- Purpose: verifies Clang warns that OpenACC has no runtime effect unless CIR is enabled.
- Important configuration: `-fopenacc` alone warns; adding `-fclangir` before or after suppresses the warning.
- Dependencies/integration: feature gating between OpenACC parsing and CIR codegen pipeline.
- Risks/study notes: this is a policy/UX test for partially implemented support.

## `sources/llvm-project/clang/test/Driver/openacc.c`
- Purpose: simple forwarding test for `-fopenacc`.
- Important configuration: `-###` must show `-fopenacc` reaching `-cc1`.
- Dependencies/integration: minimal driver-plumbing coverage.
- Risks/study notes: baseline companion to the CIR warning test.

## `sources/llvm-project/clang/test/Driver/openbsd.c`
- Purpose: extensive OpenBSD C driver suite covering link modes, profiling variants, per-arch CPU/assembler/linker defaults, sysroot forwarding, PIE/static-PIE startup files, secure-plt, unwind-table defaults, `--no-relax`, LTO plugin opts, and hardening flags on AArch64/AMD64.
- Important configuration: checks `gcrt0.o`, `crtbeginS.o`, `-nopie`, `-EB/-EL` for MIPS64, `-mbranch-target-enforce`, `-fcf-protection=branch`, `-fno-jump-tables`, and more.
- Dependencies/integration: primary OpenBSD OS-driver coverage across many targets.
- Risks/study notes: broad, brittle, and valuable. Architecture-specific defaults are the main knowledge payload.

## `sources/llvm-project/clang/test/Driver/openbsd.cpp`
- Purpose: C++-specific OpenBSD link/include behavior.
- Important configuration: default C++ links add `-lc++ -lc++abi -lpthread -lm`; profiling mode switches to `_p` variants; sysroot include checks validate libc++ path handling with/without trailing slash.
- Dependencies/integration: complements `openbsd.c`.
- Risks/study notes: mostly link/runtime and include-path coverage.

## `sources/llvm-project/clang/test/Driver/openmp-library-path.c`
- Purpose: verifies OpenMP runtime library search path injection.
- Important configuration: `-fopenmp=libomp` with a fake install dir should add an `-L` pointing into `%S/Inputs/basic_linux_tree`.
- Dependencies/integration: depends on `-ccc-install-dir`-relative runtime discovery.
- Risks/study notes: tiny path-discovery regression test.

## `sources/llvm-project/clang/test/Driver/openmp-offload-gpu.c`
- Purpose: very broad OpenMP GPU offload driver suite for NVPTX/AMDGPU covering arch selection, PTXAS `-c` policy, libomptarget bitcode discovery, CUDA version checks, debug-info mode translation, CUDA-mode flag forwarding, wrapper headers, offload phase/binding graphs, host-only/device-only modes, offload LTO, device compiler/linker flag forwarding, runtime-library forwarding, and profiling/sanitizer forwarding when device runtimes exist.
- Important configuration: uses `-fopenmp-targets`, `--offload-arch`, `-Xopenmp-target`, `-foffload-lto`, `-fopenmp-target-jit`, `-nogpulib/-nogpuinc`, and resource-dir overrides. Checks both command shapes and multi-stage bindings.
- Dependencies/integration: this is one of the central end-to-end offload driver regression files.
- Risks/study notes: dense and policy-heavy. Good study anchor for OpenMP offload pipeline structure and device runtime discovery rules.

## `sources/llvm-project/clang/test/Driver/openmp-offload-headers.c`
- Purpose: checks automatic injection of OpenMP device wrapper headers for GPU offload compilations.
- Important configuration: device cc1 commands should include `openmp_wrappers` and `__clang_openmp_device_functions.h`; `-nostdinc` or `-nogpuinc` disables this.
- Dependencies/integration: tied to OpenMP GPU device compilation setup.
- Risks/study notes: distinguishes builtin-wrapper injection from normal include search.

## `sources/llvm-project/clang/test/Driver/openmp-offload-infer.c`
- Purpose: validates automatic offload target inference from `--offload-arch=` values.
- Important configuration: mixed `sm_52` and `gfx803/gfx908` should synthesize NVPTX and AMDGPU device compilations and bindings; invalid architecture like `skylake` should error unless explicit `-fopenmp-targets` is used; `-fno-openmp` disables offload.
- Dependencies/integration: cross-checks inferred target family, bindings, and linker-wrapper packaging.
- Risks/study notes: important for user-facing convenience behavior; failure diagnostics are part of the contract.

## `sources/llvm-project/clang/test/Driver/openmp-offload-jit.c`
- Purpose: tests `-fopenmp-target-jit` and its enforced LTO-mode pipeline.
- Important configuration: phase graph must use `lto-bc` for device backend and embed bitcode via `clang-linker-wrapper --embed-bitcode`; incompatible with `-fno-offload-lto` and `-foffload-lto=thin`.
- Dependencies/integration: offload phase planning and linker-wrapper mode selection.
- Risks/study notes: JIT mode is modeled as mandatory full offload LTO, even if the user tries to disable or thin it.
