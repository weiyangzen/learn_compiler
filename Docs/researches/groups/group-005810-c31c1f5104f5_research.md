## `sources/llvm-project/clang/test/Driver/fsanitize.c`
Purpose: large common driver regression suite for `-fsanitize=*` parsing, target support, mutual exclusion, and cc1/linker forwarding. Important coverage includes sanitizer incompatibility diagnostics, last-flag-wins behavior for `-f(no-)sanitize-*` suboptions, target-specific enable/disable rules, runtime library insertion on PS4/PS5/Fuchsia-like targets, and ABI/config flags such as HWASan ABI, MSan track-origins, ASan field padding, TSan instrumentation toggles, and pointer compare/subtract coupling to ASan. Dependencies/integration: pure LIT `RUN:` lines using `%clang`/`%clang_cl` and `FileCheck`; this file exercises Driver option plumbing rather than sanitizer runtime code. Risks/study notes: very broad and regex-heavy, so failures can be noisy and ordering-sensitive; when studying driver behavior, map each block to `Options.td` parsing plus target/toolchain sanitizer capability tables.

## `sources/llvm-project/clang/test/Driver/fsemantic-interposition.c`
Purpose: verifies when the driver forwards `-fsemantic-interposition`, suppresses it, or emits the fallback `-fhalf-no-semantic-interposition`. Key configuration is PIC vs non-PIC/PIE, explicit `-fno-semantic-interposition`, and target support for local aliases (`aarch64`, `riscv*`, `i386`, `x86_64` vs `ppc64le`). Integration role: checks cc1 flag selection only. Risk/study note: semantics are subtle because “disabled” may still mean the half-mode fallback, so driver logic must be read alongside target alias-support checks.

## `sources/llvm-project/clang/test/Driver/fseparate-named-sections.c`
Purpose: minimal toggle test for `-fseparate-named-sections`. It checks direct forwarding and last-flag-wins cancellation via `-fno-separate-named-sections`. Integration is only cc1 option propagation. Risk/study note: tiny test, so it will not catch target-specific behavior or linker interactions.

## `sources/llvm-project/clang/test/Driver/fsjlj-exceptions.c`
Purpose: validates when `-fexceptions` implies or does not imply `-exception-model=sjlj`. Important cases are iOS ARM defaulting to SJLJ and MinGW using SJLJ only when explicitly requested via `-fsjlj-exceptions`. Dependencies: driver `-###` output only. Study note: useful entry point for exception-model target defaults in the driver/toolchain layer.

## `sources/llvm-project/clang/test/Driver/fsplit-machine-functions.c`
Purpose: checks `-fsplit-machine-functions` gating and forwarding. It requires profile-use for normal compilation, emits LTO plugin opts under `-flto`, supports explicit disablement, and rejects unsupported targets such as `arm-unknown-linux`. Dependencies include `llvm-profdata merge` and an input `.proftext`. Risk/study note: behavior splits between cc1 and linker-plugin paths, so failures may come from different layers.

## `sources/llvm-project/clang/test/Driver/ftime-trace-offload.cpp`
Purpose: verifies `-ftime-trace` filename generation for HIP and CUDA offloading, including multi-arch device traces, host traces, explicit output directories, `--save-temps`, and the new offload driver. Important config is target/arch naming in JSON filenames. Integration role: driver constructs per-action trace paths across host/device compilations. Risk/study note: path formatting is platform-sensitive and the test intentionally regexes separators.

## `sources/llvm-project/clang/test/Driver/ftime-trace-sections.cpp`
Purpose: produces a simple timed compilation unit for validating trace section nesting/order with the companion Python checker. Symbols are trivial template/function definitions (`foo`, `bar`) chosen to force frontend/codegen activity. Integration role: acts as fixture data rather than testing driver text directly. Study note: real logic lives in `ftime-trace-sections.py`.

## `sources/llvm-project/clang/test/Driver/ftime-trace-sections.py`
Purpose: validates structural properties of emitted time-trace JSON. Important symbols are `is_inside`, `is_before`, and event filters for `"CodeGen Function"`, `"Frontend"`, and `"Backend"`; it also checks `beginningOfTime` against wall clock. Dependencies: stdin JSON from the previous test, Python `json/sys/time`. Risks: assumes trace event names stay stable and uses coarse temporal assertions; useful for studying trace schema expectations rather than driver option parsing.

## `sources/llvm-project/clang/test/Driver/ftime-trace.cpp`
Purpose: end-to-end driver and output-format test for `-ftime-trace`, custom filenames/directories, per-input naming under multi-file compile/link, `-dumpdir`, and unused-argument diagnostics for assembler mode. Important checks cover JSON keys, process/thread metadata, verbose/granularity forwarding, and host compile naming rules. Dependencies: `%clangxx`, `cat`, inline Python JSON pretty-print, `FileCheck`. Risk/study note: filename synthesis logic is dense here; this is the main reference for trace path behavior.

## `sources/llvm-project/clang/test/Driver/fubsan-strip-path-components.cpp`
Purpose: single-option forwarding check for `-fsanitize-undefined-strip-path-components=<N>`. Integration role: ensures the driver preserves the numeric argument into cc1. Risk/study note: no validation of bad values or runtime effect.

## `sources/llvm-project/clang/test/Driver/fuchsia.c`
Purpose: broad Fuchsia C-driver matrix covering triples, default hardening flags, linker invocation, startup/runtime libraries, sanitizer/XRay/profile runtime insertion, frame-pointer policy, LTO plugin opts, split DWARF naming, and suppressions under `-nodefaultlibs`/`-nostdlib`/`-nolibc`. Important configuration includes per-arch defaults (`safe-stack` on x86_64, `shadow-call-stack` on AArch64/RISCV64, outline atomics on AArch64, `-X` on RISCV64) plus Fuchsia-specific `ld.lld` flags and sanitizer runtime objects. Dependencies: resource-dir/sysroot fixtures and `FileCheck`. Risks/study notes: this is high-value target policy coverage but also brittle because many checks depend on exact linker argument order.

## `sources/llvm-project/clang/test/Driver/fuchsia.cpp`
Purpose: analogous Fuchsia test for C++, focusing on libc++ include/library search, `-stdlib` validation, `-static-libstdc++`, `-nostdlib++`, and multilib selection based on exceptions/sanitizers/C++ ABI compatibility. Important checks are internal include paths like `asan+noexcept` and `compat`, plus corresponding `-L` directories and `-print-multi-directory`. Integration role: exercises Fuchsia toolchain multilib selection. Risk/study note: multilib composition rules are encoded indirectly via expected path suffixes, so this is a good map for target C++ variant resolution.

## `sources/llvm-project/clang/test/Driver/function-alignment.c`
Purpose: tests normalization/validation of `-falign-functions[=N]` into LLVM’s `-function-alignment`. Important behavior: default/`=1` omit the flag, `=2` maps to `"1"`, `=3`/`=4` map to `"2"`, and invalid integral inputs diagnose. Study note: this reveals power-of-two style lowering rather than direct passthrough.

## `sources/llvm-project/clang/test/Driver/function-sections.c`
Purpose: verifies toggles for `-ffunction-sections`, `-fdata-sections`, `-f(no-)unique-section-names`, and LTO plugin propagation of section settings. Important behavior is last-flag-wins and explicit plugin opts `-function-sections=1/0`, `-data-sections=1/0`. Integration role: bridges front-end section flags into both cc1 and linker-plugin state. Risk/study note: default plugin behavior is intentionally absence-based, so regressions may show up as unexpected extra opts.

## `sources/llvm-project/clang/test/Driver/funique-basic-block-section-names.c`
Purpose: toggle test for `-funique-basic-block-section-names`. It checks plain forwarding and cancellation by `-fno-unique-basic-block-section-names`. Study note: isolated option coverage only.

## `sources/llvm-project/clang/test/Driver/funique-internal-linkage-names.c`
Purpose: toggle test for `-funique-internal-linkage-names` and its negation. Integration role: confirms driver forwards the flag only when enabled. Risk/study note: no semantic validation beyond presence/absence.

## `sources/llvm-project/clang/test/Driver/fuse-ld-windows.c`
Purpose: Windows-specific regression for `-fuse-ld=` name resolution, ensuring `.exe` suffixes are optional both via `-B` lookup and full paths. Integration role: tests linker executable discovery on Windows hosts while cross-targeting Linux. Risk/study note: host-platform dependency is explicit via `REQUIRES: system-windows`.

## `sources/llvm-project/clang/test/Driver/fuse-ld.c`
Purpose: main `-fuse-ld=` behavior test set. Important coverage includes deprecation warnings for absolute paths (`-Wfuse-ld-path`/`-Wextra`), valid/invalid linker-name selection on FreeBSD/Android/Windows/UEFI, and toolchain-based linker path derivation. Dependencies: tree fixtures for FreeBSD/Android/Windows and `FileCheck`. Study note: good reference for the distinction between linker “flavor” names (`bfd`, `gold`, `lld`) and deprecated explicit paths.

## `sources/llvm-project/clang/test/Driver/fuse-lipo.c`
Purpose: tests Darwin `-fuse-lipo=` selection for fat binary assembly. Important behavior: custom lipo tool is only meaningful when multiple `-arch` values are present; otherwise the driver warns the flag is unused. Integration role: controls the post-link/fat-binary tool choice. Risk/study note: narrow feature surface, but useful for Darwin multi-arch pipeline study.

## `sources/llvm-project/clang/test/Driver/fuzzer.c`
Purpose: checks `-fsanitize=fuzzer` driver augmentation. Important symbols/configuration are added coverage flags, libFuzzer runtime linkage suppression for shared objects or `fuzzer-no-link`, standard library choice/static linking behavior, and ensuring `-lm` is linked with sanitizer runtimes. Integration role: validates that the driver treats fuzzer mode as both sanitizer selection and coverage policy. Risk/study note: platform-dependent stdlib defaults are central here.

## `sources/llvm-project/clang/test/Driver/fveclib.c`
Purpose: comprehensive test for `-fveclib=` selection, target gating, linker additions, LTO plugin mapping, and implicit `-fmath-errno` policy. Important values are `none`, `Accelerate`, `libmvec`, `AMDLIBM`, `MASSV`, `Darwin_libsystem_m`, `SLEEF`, and `ArmPL`; warnings verify when later args re-enable math errno after a veclib implicitly disabled it. Integration role: ties driver floating-point mode, target support, linker libs/frameworks, and LTO options together. Risk/study note: one of the better files for studying multi-flag policy interactions in the driver.

## `sources/llvm-project/clang/test/Driver/fzero-initialized-in-bss.c`
Purpose: tests that default/explicit `-fzero-initialized-in-bss` emits nothing, while trailing `-fno-zero-initialized-in-bss` is forwarded. Integration role: last-flag-wins option plumbing. Risk/study note: minimal coverage only.

## `sources/llvm-project/clang/test/Driver/gcc-install-dir.cpp`
Purpose: validates explicit `--gcc-install-dir=` handling for native/multiarch GCC layouts and `-m32`, plus rejection of non-installation directories. Important checks are derived C++ include paths and `-L` search paths rooted at the chosen GCC install. Dependencies: Arch and Debian fixture sysroots. Study note: useful for understanding how explicit GCC installs bypass normal detection heuristics.

## `sources/llvm-project/clang/test/Driver/gcc-param.c`
Purpose: smoke test that GCC-style `--param ssp-buffer-size=1` is accepted in a link-style invocation under `-Werror`. It has no `FileCheck`; success is the assertion. Integration role: compatibility coverage for forwarded GCC params. Risk/study note: because it is silent-on-success, failures can be less descriptive.

## `sources/llvm-project/clang/test/Driver/gcc-toolchain-libstdcxx.cpp`
Purpose: tests current GCC installation selection when candidate versions differ in whether they contain libstdc++ headers, and verifies the warning about future preference changes. Important output is candidate enumeration plus selected install path. Integration role: documents transitional behavior in GCC detection heuristics. Risk/study note: this is policy-warning coverage, not just path resolution.

## `sources/llvm-project/clang/test/Driver/gcc-toolchain-rt-libs-multi.cpp`
Purpose: validates that `--gcc-toolchain` contributes runtime library paths in multilib layouts, while libstdc++ headers are only added under `-stdlib=libstdc++`. Important matrix is x86_64 vs `-m32`, and `libstdc++` vs `libc++`. Study note: compare with the non-multilib companion test to isolate 32-bit path selection.

## `sources/llvm-project/clang/test/Driver/gcc-toolchain-rt-libs.cpp`
Purpose: simpler non-multilib form of the previous test. It ensures runtime `-L` paths come from the GCC toolchain regardless of stdlib choice, but libstdc++ headers only appear for `-stdlib=libstdc++`. Integration role: separation of runtime-library discovery from standard-library header selection.

## `sources/llvm-project/clang/test/Driver/gcc-toolchain.cpp`
Purpose: basic end-to-end `--gcc-toolchain=` test for header search and linker toolchain detection, plus a check that `-B` alone does not trigger the same GCC installation detection. Important checks include C++ include directories, `crtbegin.o`, and target-specific cross linker/startup file discovery. Study note: this is the foundational GCC toolchain regression test in the set.

## `sources/llvm-project/clang/test/Driver/gcc-triple.cpp`
Purpose: verifies `--gcc-triple=` constrains GCC installation discovery when the triple exists and is ignored when it does not. Important output is selected GCC installation in verbose mode. Integration role: narrows GCC search namespace without forcing a nonexistent path. Risk/study note: negative case only checks absence of the requested triple string.

## `sources/llvm-project/clang/test/Driver/gcc_forward.c`
Purpose: ensures GCC-toolchain fallback linking forwards only the correct linker-style options and suppresses driver/frontend-only ones such as `-Xclang`, `-mlinker-version`, warnings, and `-march`. Integration role: command sanitization when Clang invokes GCC as linker driver. Study note: key file for understanding argument partitioning between cc1 and external GCC.

## `sources/llvm-project/clang/test/Driver/gcodeview-command-line.c`
Purpose: tests CodeView command-line emission control on Windows for both `clang_cl` and GCC-style driver modes. Important behavior: default enabled with `/Z7`, explicit `-gcodeview-command-line` vs `-gno-codeview-command-line`, and last-flag-wins. Integration role: debug info option plumbing into cc1/CodeView generation. Risk/study note: no functional PDB validation, only flag forwarding.

## `sources/llvm-project/clang/test/Driver/gcodeview-ghash.c`
Purpose: tests `-gcodeview-ghash` enable/disable behavior. Important nuance: it only takes effect with CodeView debug info active; standalone `clang_cl -gcodeview-ghash` without `/Z7` remains ineffective. Integration role: conditional forwarding based on debug format selection.

## `sources/llvm-project/clang/test/Driver/gen-cdb-fragment.c`
Purpose: validates `-gen-cdb-fragment-path` JSON fragment emission, naming, working-directory handling, suppression under `-###`, and precedence of `-MJ`. Important checks ensure the fragment contains directory/file/output/arguments and excludes the generation flag itself. Dependencies: filesystem ops (`rm`, `mkdir`, `ls`, `cat`). Risk/study note: file-emission behavior is side-effect based, so this is closer to integration testing than pure driver text checking.

## `sources/llvm-project/clang/test/Driver/global-isel.c`
Purpose: exercises `-fglobal-isel` / `-fexperimental-isel` aliases, warning policy, and target/optimization-level specific abort behavior. Important checks: `-mllvm -global-isel=1/0`, incomplete-support warnings on AArch64 at higher opt levels and on x86_64, and optional warning suppression via `-Wno-global-isel`. Study note: shows that enablement and “abort on fallback” are separate driver decisions.

## `sources/llvm-project/clang/test/Driver/gold-lto-samplepgo.c`
Purpose: small regression ensuring sample PGO input is converted into a gold/LTO plugin option (`-plugin-opt=sample-profile=`). Integration role: driver bridges Clang sample profile flags into linker plugin configuration. Risk/study note: only one happy-path assertion.

## `sources/llvm-project/clang/test/Driver/gpu-libc.c`
Purpose: tests GPU libc/sysroot header search and when device linkers get `-lc` during offloading. Important configuration covers AMDGPU/NVPTX internal include paths, suppression with `-nogpuinc`/`-nostdinc`/`-nobuiltininc`, OpenMP device-linker `-lc`, and explicit absence of `-lc` for HIP/CUDA compilation modes that should not add it. Study note: this file is about driver/toolchain header/runtime injection, not libc implementation.

## `sources/llvm-project/clang/test/Driver/haiku.c`
Purpose: validates Haiku C include search, linker command structure, startup objects, ARM default CPU, RISCV64 `--no-relax`, and LTO plugin flags. Important paths are the many fixed `/boot/system/...` header directories and Haiku-specific runtime objects (`crti.o`, `crtbeginS.o`, `start_dyn.o`, `init_term_dyn.o`). Integration role: documents Haiku toolchain policy end to end. Risk/study note: header list is long and order-sensitive, so this is a brittle but valuable platform contract.

## `sources/llvm-project/clang/test/Driver/haiku.cpp`
Purpose: Haiku C++ header search test, contrasting libstdc++ and libc++ layouts. Important checks are GCC-derived libstdc++ paths versus `/boot/system/develop/headers/c++/v1` for libc++. Integration role: C++ stdlib selection on Haiku. Study note: narrow companion to `haiku.c`.

## `sources/llvm-project/clang/test/Driver/heinous-gnu-extensions.c`
Purpose: ensures `-fheinous-gnu-extensions` suppresses `invalid-gnu-asm-cast` as an error via `-Wno-error=invalid-gnu-asm-cast`. Integration role: option-to-diagnostic policy mapping. Risk/study note: tiny flag-plumbing regression only.

## `sources/llvm-project/clang/test/Driver/hexagon-cpu-default.c`
Purpose: checks the default Hexagon CPU selection is `hexagonv68`. Integration role: baseline target default for later Hexagon feature inference. Study note: very small but high leverage because many other Hexagon tests assume this defaulting logic is correct.

## `sources/llvm-project/clang/test/Driver/hexagon-default-build-attributes.s`
Purpose: validates default emission of Hexagon build attributes for assembly, explicit enable/disable toggles, and that the option is unused for C/C++. Important signal is `-hexagon-add-build-attributes`. Integration role: assembler-specific driver behavior. Risk/study note: distinguishes assembly pipeline from codegen pipeline clearly.

## `sources/llvm-project/clang/test/Driver/hexagon-hvx-ieee-fp.c`
Purpose: tests the Hexagon HVX IEEE FP feature flag. Important behavior: `-mhvx-ieee-fp` adds `+hvx-ieee-fp`, `-mno-hvx-ieee-fp` removes it, and diagnostics require both HVX enabled and HVX version `v68+`. Integration role: target-feature derivation plus argument validation.

## `sources/llvm-project/clang/test/Driver/hexagon-hvx-qfloat.c`
Purpose: same structure as the IEEE FP test but for `-mhvx-qfloat`. Important checks require HVX and HVX version `v68+`, with `+hvx-qfloat`/`-hvx-qfloat` feature toggles. Study note: together with the previous file, this isolates per-feature validation from the larger HVX matrix.

## `sources/llvm-project/clang/test/Driver/hexagon-hvx.c`
Purpose: exhaustive Hexagon HVX option-resolution suite. Important configuration covers enabling/disabling HVX, inferring HVX version from `-mhvx` plus CPU, explicit `-mhvx=vNN`, conflict resolution with later flags, HVX length selection (`64b`/`128b`), qfloat/ieee-fp subfeatures, and diagnostics when subfeatures are used without HVX. Integration role: central specification for Hexagon vector feature precedence in the driver. Risks/study notes: large precedence matrix is easy to regress; this is the main study file for Hexagon target-feature option semantics.

## `sources/llvm-project/clang/test/Driver/hexagon-long-calls.c`
Purpose: verifies `-mlong-calls` toggles the `+long-calls` target feature and that default is off. Integration role: straightforward target-feature plumbing.

## `sources/llvm-project/clang/test/Driver/hexagon-memops.c`
Purpose: checks `-mmemops` and `-mno-memops` map to `+memops` / `-memops`. Study note: another single-feature target toggle test.

## `sources/llvm-project/clang/test/Driver/hexagon-nvj.c`
Purpose: validates `-mnvj` toggling to `+nvj` and negation to `-nvj`. Integration role: per-feature Hexagon target flag.

## `sources/llvm-project/clang/test/Driver/hexagon-nvs.c`
Purpose: validates `-mnvs` toggling to `+nvs` and negation to `-nvs`. Study note: identical structure to other single-feature Hexagon tests.

## `sources/llvm-project/clang/test/Driver/hexagon-packets.c`
Purpose: validates `-mpackets` / `-mno-packets` mapping to `+packets` / `-packets`. Integration role: target-feature forwarding only.

## `sources/llvm-project/clang/test/Driver/hexagon-toolchain-elf.c`
Purpose: massive Hexagon ELF toolchain regression suite covering include paths, `-nostd*` controls, CPU/version-specific library directories, linker choice, startup files, `-static`/`-shared`, `-nolibc`, `-moslib`, linker passthrough options, PIC/small-data thresholds, PIE, external assembler flags, reserved registers/features, defaults like `-fno-use-init-array`, and ThinLTO plugin options. Dependencies include the fixture Hexagon tree and both `ld`/`hexagon-link`/`ld.lld` paths. Integration role: definitive platform contract for bare-metal Hexagon ELF. Risks/study notes: this is the highest-density Hexagon driver test; use it to trace how CPU, PIC, small-data, and libc-selection decisions interact.

## `sources/llvm-project/clang/test/Driver/hexagon-toolchain-linux.c`
Purpose: Hexagon Linux/musl toolchain policy test. Important coverage includes musl dynamic linker, startup file selection, effects of `-nostdlib`/`-nostartfiles`/`-nodefaultlibs`/`-nolibc`, libc++ include paths, unwindlib policy (`libunwind` allowed, `libgcc` rejected), default PIE on musl, sanitizer-specific library search directories, and ThinLTO plugin opts. Integration role: Linux-hosted counterpart to the ELF bare-metal test. Study note: especially useful for libc/runtime-policy differences between musl and bare-metal Hexagon.

## `sources/llvm-project/clang/test/Driver/hexagon-toolchain-picolibc.c`
Purpose: validates Hexagon Picolibc toolchain behavior for both `hexagon-none-elf` and `hexagon-h2-elf`. Important checks cover include roots under `target/picolibc/...`, different startup objects (`crt0-semihost.o` vs `crt0-noflash-hosted.o`), default forced `compiler-rt`, C++ unwind defaults, `-nolibc`/`-nostd*` behavior, and library search paths across CPU/G0/PIC variants. Integration role: documents a newer alternative libc/toolchain mode. Risk/study note: target triple materially changes startup/libs, so H2 and non-H2 paths must be studied separately.

## `sources/llvm-project/clang/test/Driver/hexagon-vectorize.c`
Purpose: checks that `-fvectorize` on Hexagon emits the autovectorization backend knob only when requested, and warns if HVX is not enabled. Important output is `-mllvm -hexagon-autohvx` plus the prerequisite warning. Integration role: bridges generic vectorization flags to Hexagon-specific backend enablement.

## `sources/llvm-project/clang/test/Driver/hip-spirv-backend-bindings.c`
Purpose: verifies `-ccc-print-bindings` for HIP offload using the SPIR-V backend, with and without RDC and in offload-device-only mode. Important pipeline artifacts are `.hipi`, temporary/device `.bc`, packaged `.out`, `.hipfb`, host `.bc/.s/.o`, and linker-wrapper stages. Integration role: binding-level visibility into how the driver wires SPIR-V device compilation into host/offload flows. Study note: good companion to the phases and opt tests.

## `sources/llvm-project/clang/test/Driver/hip-spirv-backend-opt.c`
Purpose: validates actual backend mode selection under `-use-spirv-backend` across `-S`, `--offload-device-only`, and `-fgpu-rdc`, and confirms the new driver does not invoke `llvm-spirv`. Important checks distinguish `-emit-obj`, `-emit-llvm-bc`, `-emit-llvm`, and `-S` on triple `spirv64-amd-amdhsa`, plus linker-wrapper extraction args. Integration role: option-to-action selection for the SPIR-V backend path. Risk/study note: this file documents a non-obvious design choice: RDC/device-only may intentionally stop at LLVM IR.

## `sources/llvm-project/clang/test/Driver/hip-spirv-backend-phases.c`
Purpose: verifies `-ccc-print-phases` for HIP SPIR-V pipelines in normal, RDC, device-only, and textual-output modes. Important symbols are the numbered phase graph nodes showing preprocess/compile/backend/offload/package/linker-wrapper sequencing. Integration role: phase-graph contract for the SPIR-V offload path. Study note: use this to understand structure; use the bindings test to understand concrete tool invocations.

## `sources/llvm-project/clang/test/Driver/hip-spirv-linker-crash.c`
Purpose: regression test that SPIR-V compilation does not forward irrelevant `-Xlinker`/`-mllvm` args into the internal `llvm-link` step. Important check: `llvm-link` appears, but `opt-bisect-limit` and `-mllvm` do not. Integration role: argument filtering correctness inside a multi-step device pipeline. Risk/study note: narrow crash-prevention test, but valuable because it guards an internal-tool invocation boundary.

## `sources/llvm-project/clang/test/Driver/hip-spirv-translator-new-driver.c`
Purpose: regression for a `--offload-new-driver`/`-save-temps` crash caused by identical input/output names in `clang-linker-wrapper`. Important check forbids the same file in both positions and expects a `.hipfb` output instead. Integration role: temporary-file naming correctness in offload linking.

## `sources/llvm-project/clang/test/Driver/hipstdpar.c`
Purpose: tests HIP Standard Parallelism Acceleration driver setup. Important behavior: emits an error when the library path is missing, and when present rewrites compilation to HIP mode, adds `-idirafter` paths for `thrust`, `rocprim`, and the HIPSTDPAR root, includes `hipstdpar_lib.hpp`, and adds runtime search/link hints on link. Integration role: high-level feature enablement that injects headers and runtime pathing. Risk/study note: this is driver configuration only; it does not validate stdpar semantics.

## `sources/llvm-project/clang/test/Driver/hurd.cpp`
Purpose: comprehensive GNU/Hurd C++ toolchain test for both i686 and x86_64, static/shared/cross cases. Important checks cover GCC-derived libstdc++ include paths, Hurd glibc extern C include roots, dynamic linker names, `crtbegin*` variants, multilib `-L` paths, and cross `as`/`ld` tool selection with `--gcc-toolchain`. Integration role: platform toolchain discovery and linker policy. Risk/study note: path expectations are Debian-specific in places, explicitly noted in comments.

## `sources/llvm-project/clang/test/Driver/ibm-profiling.c`
Purpose: tests profiling option behavior on z/OS and AIX. Important coverage: `-pg` is rejected on z/OS, `-p` remains meaningful for non-linking on AIX, and on AIX the last of `-p`/`-pg` determines startup object (`mcrt0.o` vs `gcrt0.o`) and profiled library search paths. Integration role: target-specific profiling runtime selection. Study note: this is a compact example of argument-precedence affecting linker startup/runtime objects.
