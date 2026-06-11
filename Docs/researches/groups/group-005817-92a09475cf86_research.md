## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-neoverse-v1.c`
Purpose: regression test for `--print-enabled-extensions` with `--target=aarch64 -mcpu=neoverse-v1`. Important checks are the exact FEAT table, especially crypto/SVE/LSE/NV/PAuth/RAS coverage, plus `--implicit-check-not=FEAT_` to reject stray feature rows; it depends on `aarch64-registered-target`, `%clang`, and `FileCheck`. Integration role: locks the CPU-name to feature-set mapping exposed by the driver. Risk/study note: failures can come from feature additions, reordered output, or wording changes in descriptions.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-neoverse-v2.c`
Purpose: verifies the printed enabled-extension list for `-mcpu=neoverse-v2`. The notable symbols are newer features relative to v1 such as `FEAT_BTI`, `FEAT_MTE/MTE2`, `FEAT_SB`, `FEAT_SPECRES`, `FEAT_SVE2`, `FEAT_TRBE`, and `FEAT_CSV2_2`; dependencies remain lit `%clang` plus `FileCheck`. Integration role: ensures the driver exposes the more advanced Neoverse v2 contract. Risk/study note: this file is sensitive to exact feature evolution and output ordering.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-neoverse-v3.c`
Purpose: checks the AArch64 extension table for `-mcpu=neoverse-v3`. Important expected additions include `FEAT_AMUv1p1`, `BRBE`, `ECV`, `FGT`, `HCX`, `LS64*`, `RME`, `SPEv1p2`, `WFxT`, and `XS`, making this a coverage point for Armv8.7+/virtualization/security growth. Integration role: regression guard for one of the richest server CPU presets. Risk/study note: high churn risk because this CPU aggregates many independently changing architectural features.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-neoverse-v3ae.c`
Purpose: same driver surface as `neoverse-v3`, but for the `neoverse-v3ae` CPU alias/preset. The checked feature list is effectively the same rich set as v3, so this test primarily validates the distinct CPU spelling maps to the intended extension bundle. Integration role: alias-specific regression coverage in the CPU database. Risk/study note: if AE diverges semantically later, this copy must evolve separately or it will mask intended differences.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-olympus.c`
Purpose: verifies `-mcpu=olympus` produces a very broad Armv9-era feature table. Key symbols include `FEAT_CHK`, `FAMINMAX`, `FP8*`, `LUT`, `MEC`, `SVE_AES`, `SVE_SHA3`, and `SVE_SM4`, in addition to standard crypto/SVE2/MTE/RME items. Integration role: tests an aggressive vendor CPU preset with both scalar and vector crypto/FP extensions. Risk/study note: because it mixes many late-generation features, it is brittle to extension renames and description edits.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-oryon-1.c`
Purpose: checks the extension printout for `-mcpu=oryon-1`. The expected set is modern but narrower than `olympus`: it includes `AMUv1p1`, `BTI`, `ECV`, `FGT`, `FlagM2`, `SB`, `SPECRES`, and crypto features, but notably no SVE/SVE2 lines in the visible output. Integration role: captures Qualcomm-style CPU preset behavior in the shared driver printer. Risk/study note: useful for studying absence as much as presence, since missing SVE-like lines are part of the contract.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-saphira.c`
Purpose: validates a relatively compact feature set for `-mcpu=saphira`. Important checks are legacy Armv8.x server features such as `AES/PMULL`, `AdvSIMD`, `CCIDX`, `DPB`, `DotProd`, `LSE2`, `MPAM`, `NV/NV2`, `PAuth`, `RAS`, `SPE`, and `VHE`. Integration role: baseline coverage for an older/leaner AArch64 CPU profile. Risk/study note: because the list is short, any accidental feature enablement is easy to catch via the implicit negative check.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-thunderx.c`
Purpose: simple litmus test for the very small feature set of `-mcpu=thunderx`. It checks only `AES/PMULL`, `AdvSIMD`, `CRC32`, `FP`, `PMUv3`, and `SHA1/SHA256`, so this is effectively a low-feature baseline. Integration role: regression point for older Cavium CPU modeling. Risk/study note: even small output format changes matter because the test is intentionally minimal.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-thunderx2t99.c`
Purpose: verifies `thunderx2t99` adds a small Armv8.1-era increment over `thunderx`. Key extra rows are `LOR`, `LSE`, `PAN`, `RDM`, and `VHE`, showing the driver’s step-up in CPU capability modeling. Integration role: confirms a specific vendor tuning name maps to the correct moderate feature bundle. Risk/study note: compact differential coverage makes it useful for spotting accidental regressions in v8.1 features.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-thunderx3t110.c`
Purpose: checks a more advanced ThunderX preset. Important rows include `CCIDX`, `DPB`, `FCMA`, `JSCVT`, `LRCPC`, `PAN2`, `PAuth`, `RAS`, and `UAO`, which positions it between the old ThunderX family and newer Neoverse-class CPUs. Integration role: vendor-specific regression coverage for feature progression across CPU generations. Risk/study note: the exact mix of Armv8.2/v8.3 features is the main contract here.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-thunderxt81.c`
Purpose: verifies `thunderxt81` keeps the same minimal legacy feature set as `thunderx`. Important dependency/configuration points are `aarch64-registered-target`, `%clang`, and strict `FileCheck` matching of six rows only. Integration role: confirms multiple CPU spellings share the intended baseline behavior. Risk/study note: duplicate-looking tests like this mainly defend alias tables.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-thunderxt83.c`
Purpose: same style of regression test for `thunderxt83`. The visible contract is identical to the minimal ThunderX list, so the main symbol under test is the CPU name itself and its mapping to the printed features. Integration role: alias/variant coverage in the AArch64 CPU database. Risk/study note: useful when refactoring CPU aliases because behavioral drift would show up immediately.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-thunderxt88.c`
Purpose: validates `thunderxt88` against the same compact feature table as other early ThunderX variants. Key checks are presence of only the basic crypto/SIMD/FP/PMU rows and absence of later Armv8.x features. Integration role: protects stable driver output for another vendor CPU synonym. Risk/study note: this file is mostly about consistency across closely related names.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-tsv110.c`
Purpose: verifies the enabled extensions for `-mcpu=tsv110`. Important rows include `DPB`, `DotProd`, `FCMA`, `FHM`, `FP16`, `PAN2`, `RAS`, `SPE`, `UAO`, and `VHE`, representing a moderate Armv8.2/v8.3 profile. Integration role: regression coverage for a mid-generation AArch64 CPU preset. Risk/study note: the combination of FP16/FHM and virtualization/system features is the salient study pattern.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-andes-a25.c`
Purpose: validates `--print-enabled-extensions` for `riscv32 -mcpu=andes-a25`. Important symbols are the ordered standard extensions (`i/m/a/f/d/c`, `zicsr`, `zifencei`, `zmmul`, `zaamo`, `zalrsc`, `zca`, `zcd`, `zcf`) plus vendor `xandesperf`, and the synthesized ISA string. Integration role: checks the RISC-V printer emits both human-readable rows and canonical ISA-string serialization. Risk/study note: ordering/version formatting is critical and easy to break.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-andes-a45.c`
Purpose: same regression shape as `andes-a25` for another 32-bit Andes CPU. The visible extension set and ISA string are identical, so this primarily validates CPU-name mapping stability rather than a different feature mix. Integration role: alias/family coverage in the RISC-V CPU table. Risk/study note: duplicated expectations here are intentional guardrails around per-CPU metadata.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-andes-ax25.c`
Purpose: checks `riscv64 -mcpu=andes-ax25`. Key differences from the 32-bit Andes tests are `rv64` in the ISA string and absence of `zcf`, while retaining the same Andes performance vendor extension. Integration role: verifies width-specific ISA serialization and extension filtering for a 64-bit preset. Risk/study note: ABI/ISA-string correctness is the main thing to watch.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-andes-ax45.c`
Purpose: validates `andes-ax45` with the same visible 64-bit extension bundle as `ax25`. Important checks remain the ordered extension rows and exact `rv64...` ISA string including `xandesperf5p0`. Integration role: ensures multiple 64-bit Andes CPU names share the intended default architecture contract. Risk/study note: a seemingly redundant file still matters because CPU alias handling can regress independently.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-andes-ax45mpv.c`
Purpose: verifies a vector-enabled Andes CPU preset. Important additions over the non-`mpv` files are `v`, `zve32*`, `zve64*`, and `zvl*` rows, plus the corresponding ISA-string expansion. Integration role: regression coverage for RISC-V vector-profile emission from `-mcpu`. Risk/study note: this test couples vector umbrella extension `v` with the decomposed embedded/vector-length subset entries.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-andes-n45.c`
Purpose: checks `riscv32 -mcpu=andes-n45`. The expected output matches the other 32-bit Andes non-vector profiles, including `zcf` and `xandesperf`. Integration role: additional CPU-name coverage for Andes microarchitecture variants. Risk/study note: the ISA string is the quickest study artifact for understanding exactly which implied extensions Clang prints.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-andes-nx45.c`
Purpose: validates `riscv64 -mcpu=andes-nx45`. Its feature set matches the non-vector 64-bit Andes files, emphasizing `rv64` plus `xandesperf` without vector or compressed single-precision `zcf`. Integration role: another alias/family regression check in the RISC-V driver path. Risk/study note: width-specific extension availability is the key distinction.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-rocket-rv64.c`
Purpose: very small frontend smoke test for `--print-enabled-extensions` on `rocket-rv64`. It only asserts the command works and emits `i`, `zicsr`, and `zifencei`, explicitly calling itself a “simple litmus test.” Integration role: minimum viable RISC-V printer coverage with low maintenance cost. Risk/study note: because it is sparse, it will not catch richer extension regressions.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-sifive-p870.c`
Purpose: validates a large SiFive `rv64` CPU profile with scalar, vector, crypto, BF16, cache-block, privilege, and pointer-masking extensions. Important symbols include `b`, `v`, `zicbo*`, `zicc*`, `zfa/zfh`, `zkr/zkt`, many `zvk*` vector-crypto rows, `zvl*`, and `supm`, all echoed into a long ISA string. Integration role: high-coverage regression for advanced RISC-V CPU modeling. Risk/study note: this file is especially sensitive to implied-extension rules and ISA-string canonical ordering.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-sifive-x160.c`
Purpose: checks `sifive-x160` with `-menable-experimental-extensions`, so it covers both stable and experimental extension printing. Important rows are compressed-code-size extensions (`zce`, `zcmp`, `zcmt`), vector/BF16 pieces, vendor `xsfcease`, and experimental `zicfilp`, `zvdot4a8i`, `zvfbfa`; the ISA string must include those experimental names. Integration role: ensures experimental gating and serialization work together. Risk/study note: this is brittle to experimental version bumps.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-sifive-x180.c`
Purpose: validates a larger 64-bit SiFive profile with experimental extensions enabled. Important stable additions over `x160` include `d`, `v`, `zic64b`, `za64rs`, more `zve64*`, plus vendor FP exponential/cache-flush extensions (`xsfvf*`, `xsifivecflushdlone`); experimental rows remain `zicfilp`, `zvdot4a8i`, `zvfbfa`. Integration role: exercises mixed stable/experimental/vendor output for a high-end SiFive CPU. Risk/study note: this file strongly depends on consistent version rendering for vendor extensions.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-sifive-x390.c`
Purpose: tests another high-end SiFive vector CPU with experimental extensions. Important symbols are large vector-length guarantees (`zvl1024b` through `zvl64b`), crypto source `zkr`, cache-discard/flush vendor extensions, and experimental control-flow protection entries `zicfilp` and `zicfiss`. Integration role: regression coverage for broad vector-length and security-related extension reporting. Risk/study note: the distinction between stable and “Experimental extensions” blocks is part of the contract.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-spacemit-a100.c`
Purpose: validates a very broad `spacemit-a100` profile. Important rows combine scalar/vector crypto (`zbc`, `zbkc`, `zvbc`, `zvk*`), privilege/virtual-memory features (`sm*`, `ss*`, `sv*`), and wide `zvl*` vector lengths, all reflected in the ISA string. Integration role: strong coverage for vendor CPU defaults that combine user, supervisor, and machine-level architectural pieces. Risk/study note: useful for studying how Clang prints non-base privilege extensions alongside ISA features.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-spacemit-x100.c`
Purpose: similar broad coverage for `spacemit-x100`, with the notable addition of hypervisor support. Important symbols include base `h`, augmented hypervisor `sha`, several `sh*` hypervisor control extensions, `ssstateen`, `xsmtvdot`, plus the same vector-crypto and privilege families seen in other SpacemiT presets. Integration role: verifies that `-mcpu` can imply both ISA and virtualization-management capabilities. Risk/study note: the ISA string here is a dense summary of privilege-stack enablement.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-spacemit-x60.c`
Purpose: validates a smaller SpacemiT `rv64` vector CPU profile. Important checks are the absence of some richer crypto/vendor pieces found in `x100`, while retaining `v`, `zve*`, `zvfh*`, `zvkt`, several supervisor VM features, and `xsmtvdot`. Integration role: mid-range vendor preset coverage. Risk/study note: comparing this file to `x100` is a good study path for understanding which privilege and crypto features are optional.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-xt-c910v2.c`
Purpose: checks a T-Head `rv64` CPU profile with many vendor `xthead*` extensions but no vector umbrella `v`. Important symbols are scalar/cache/bitmanip baselines plus `xtheadba/bb/bs/cmo/condmov/fmemidx/mac/memidx/mempair/sync`, along with supervisor-memory extensions. Integration role: regression coverage for vendor-specific extension naming and ordering in printed output. Risk/study note: the vendor extension cluster is the key ABI/tooling-relevant part.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-xt-c920v2.c`
Purpose: validates a richer T-Head CPU that adds vector-related rows on top of the `c910v2` family. Important additions are `v`, `zve*`, `zvfbfmin`, `zvfbfwma`, `zvfh*`, `zvl*`, and vendor `xtheadvdot`. Integration role: tests coexistence of standard RISC-V vector subsets and T-Head vendor extensions. Risk/study note: this file is useful for spotting whether vector implications stay canonical when vendor extensions are present.

## `sources/llvm-project/clang/test/Driver/print-file-name.c`
Purpose: regression test for `-print-file-name=` path resolution. Important configurations are `-resource-dir`, `-ccc-install-dir`, target selection, and three path classes: a shared resource file, a per-target compiler-rt archive, and libc++ headers; `FileCheck` uses path-separator regexes for portability. Integration role: protects user-facing resource lookup behavior in the driver. Risk/study note: path layout changes in test `Inputs/` trees will invalidate this quickly.

## `sources/llvm-project/clang/test/Driver/print-libgcc-file-name-clangrt.c`
Purpose: verifies `-print-libgcc-file-name` honors `-rtlib=compiler-rt`. Important knobs are target triples, `--sysroot`, `-resource-dir`, optional `--gcc-toolchain`, and per-target/per-arch resource layouts; every check expects `libclang_rt.builtins.a`. Integration role: ensures libgcc-compatible queries are redirected to compiler-rt builtins on many targets, including bare-metal RISC-V. Risk/study note: target-to-runtime path mapping is the brittle part, not the archive basename.

## `sources/llvm-project/clang/test/Driver/print-libgcc-file-name-libgcc.c`
Purpose: complementary check that `-rtlib=libgcc` makes `-print-libgcc-file-name` resolve `libgcc.a`. Important dependency is `REQUIRES: libgcc`, which gates the test on toolchain availability. Integration role: guards the runtime-library selection branch opposite to compiler-rt. Risk/study note: intentionally tiny; it verifies policy, not path structure.

## `sources/llvm-project/clang/test/Driver/print-multi-directory.c`
Purpose: tests `-print-multi-directory` multilib selection output. Important configurations cover x86 `i386` vs `-m64` on a synthetic multilib sysroot and Android ARM Thumb selection via NDK-like inputs; expected outputs are `32`, `.`, and `thumb`. Integration role: regression coverage for multilib directory suffix computation. Risk/study note: this is tightly coupled to target parsing and multilib-selection logic.

## `sources/llvm-project/clang/test/Driver/print-multi-selection-flags.c`
Purpose: large matrix test for `-print-multi-flags-experimental`. Important symbols/configuration include `-multi-lib-config=...yaml`, target normalization, inferred `-mabi/-mfpu/-march`, branch protection, alignment flags, endianness, shadow-call-stack, RISC-V ISA canonicalization, passthrough `-fmultilib-flag`, ROPI/RWPI/PIC mode, and optimization-size flags. Integration role: this is a central regression suite for driver-side multilib-selection flag synthesis across ARM/AArch64/RISC-V. Risk/study note: very broad scope makes it a likely failure surface when target defaults or canonicalization rules change.

## `sources/llvm-project/clang/test/Driver/print-multiarch.c`
Purpose: asserts `-print-multiarch` is unsupported. The only important symbol is the error text, checked under an x86_64 Linux target. Integration role: locks in a deliberate non-GCC-compatible behavior. Risk/study note: if support is ever added, this test must be removed or inverted.

## `sources/llvm-project/clang/test/Driver/print-resource-dir.c`
Purpose: verifies `-print-resource-dir` echoes the configured `-resource-dir`. Important configuration is the `-DFILE=` substitution used by `FileCheck` to avoid spelling the path twice. Integration role: straightforward regression test for a user-visible driver query. Risk/study note: nearly no semantic coverage beyond exact value passthrough.

## `sources/llvm-project/clang/test/Driver/print-runtime-dir.c`
Purpose: checks `-print-runtime-dir` for a per-target resource layout. Important configuration is `--target=x86_64-pc-windows-msvc` with a resource dir containing target subdirectories; expected output is `<resource>/lib/<triple>`. Integration role: protects runtime library search-root computation. Risk/study note: this assumes per-target layout semantics rather than plain shared-lib layout.

## `sources/llvm-project/clang/test/Driver/print-search-dirs.c`
Purpose: validates `-print-search-dirs` output composition. Important dependencies are non-Windows execution, `COMPILER_PATH`, `-B` prefixes, FreeBSD sysroot inputs, and checks that program search order includes `b1:b2:cpath1:cpath2:...` while libraries point into the sysroot’s `/usr/lib`. Integration role: regression test for search-path reporting rather than actual tool execution. Risk/study note: environment dependence makes ordering bugs visible.

## `sources/llvm-project/clang/test/Driver/print-supported-cpus-aarch64.c`
Purpose: verifies `--print-supported-cpus` on Apple AArch64 targets. Important symbols are the printed CPU names and aliases (`apple-a7` through `apple-a19`, `apple-m1` through `apple-m5`, watch `apple-s*`), plus the absence of `apple-latest`. Integration role: user-facing discoverability regression for CPU databases. Risk/study note: this will churn whenever the supported Apple CPU list changes.

## `sources/llvm-project/clang/test/Driver/print-supported-cpus.c`
Purpose: checks `--print-supported-cpus`, `-mcpu=help`, and `-mtune=help` on x86 and ARM. Important expectations are target banners, sample CPU names (`corei7`, `cortex-a73`, `cortex-a75`), and no “argument unused” warning for the help aliases. Integration role: validates multiple entry points to the same CPU-listing facility. Risk/study note: only spot-checks representative CPUs, not exhaustive lists.

## `sources/llvm-project/clang/test/Driver/print-supported-extensions-aarch64.c`
Purpose: exhaustive-ish test for `--print-supported-extensions` on AArch64. Important symbols are the printed extension names, associated `FEAT_*` mappings, shorthand rows like `sve2-aes`, and very new architectural items (`cmpbr`, `cpa`, `gcs`, `lse128`, `sme2p3`, `sve2p3`, etc.); strict whitespace and implicit negative checks enforce format stability. Integration role: primary regression surface for the public AArch64 extension catalog exposed by the driver. Risk/study note: this is highly volatile because it tracks the evolving architecture taxonomy.

## `sources/llvm-project/clang/test/Driver/print-supported-extensions-arm.c`
Purpose: verifies the ARM `--print-supported-extensions` listing. Important content is the simpler two-column format and the extension names/descriptions for CRC, crypto, MVE, FP16, BF16, PACBTI, and CDE coprocessor variants. Integration role: user-facing capability discovery for ARM `-march` extensions. Risk/study note: unlike AArch64, this test does not bind to `FEAT_*` labels, so the contract is more presentation-oriented.

## `sources/llvm-project/clang/test/Driver/print-supported-extensions-riscv.c`
Purpose: very broad test for the full RISC-V extension catalog printer. Important symbols include standard, privilege, vendor, and experimental extensions, supported and experimental profiles, and the final usage guidance for `-march`; it covers everything from `i/e/m/a` through `xthead*`, `xqci*`, `xsf*`, `zicfiss`, and many profile names. Integration role: comprehensive public API test for RISC-V extension discovery. Risk/study note: because it encodes huge taxonomies and version numbers, it is extremely sensitive to spec and naming churn.

## `sources/llvm-project/clang/test/Driver/print-supported-extensions.c`
Purpose: negative test ensuring unsupported targets reject `--print-supported-extensions`. Important configuration is conditional execution when x86 is registered, and the exact diagnostic text. Integration role: prevents silent acceptance of the option on architectures without implementation. Risk/study note: if x86 ever gains support, this test becomes obsolete.

## `sources/llvm-project/clang/test/Driver/print-target-triple.c`
Purpose: verifies `-print-target-triple` canonicalizes and prints the full target triple. Important detail is that `x86_64-linux-gnu` becomes `x86_64-unknown-linux-gnu`. Integration role: guards a basic driver introspection path and canonical triple normalization. Risk/study note: simple but ABI-relevant because toolchain lookup keys often use this canonicalized form.

## `sources/llvm-project/clang/test/Driver/program-path-priority.c`
Purpose: complex search-order test for external GCC tool discovery. Important mechanisms are synthetic symlinked `clang`, temporary fake tools, `PATH`, `-B` prefixes, default-triple probing, and checks around precedence of `<triple>-gcc`, plain `gcc`, program path, PATH, and prefix directories. Integration role: documents and locks driver tool-resolution policy. Risk/study note: this is stateful and shell-heavy, so failures can be subtle; it is one of the best files for understanding real tool lookup precedence.

## `sources/llvm-project/clang/test/Driver/ps4-linker.c`
Purpose: tests PS4-specific linker flag forwarding and sysroot behavior. Important symbols are `-static`, `-lto-debug-options= -enable-jmc-instrument`, `--whole-archive -lSceDbgJmc`, `-crash-diagnostics-dir=...`, suppression of `-lto-debug-options` when unnecessary, and `--sysroot` sourcing from `SCE_ORBIS_SDK_DIR` or explicit override. Integration role: regression coverage for PS4 linker-driver specialization. Risk/study note: linker command-line text is brittle, especially around LTO/debug option formatting.

## `sources/llvm-project/clang/test/Driver/ps4-pic.c`
Purpose: validates PS4 PIC/PIE defaults and override rules. Important configuration is the interaction among `-fpic/-fPIC/-fpie/-fPIE`, `-fno-*` forms, `-mkernel`, `-mcmodel=kernel`, `-mdynamic-no-pic`, and the emitted CC1 flags `-mrelocation-model`, `-pic-level`, and `-pic-is-pie`, along with diagnostics explaining ignored `-fno-*` flags. Integration role: encodes PS4 ABI-specific relocation policy in the driver. Risk/study note: this test is policy-heavy and a good study source for how “trump-card” options override user PIC requests.

## `sources/llvm-project/clang/test/Driver/ps4-ps5-analyzer-defaults.cpp`
Purpose: checks default static-analyzer checker sets for PS4 and PS5. Important expectations are enabled groups `core`, `cplusplus`, `deadcode`, `nullability`, `unix`, with explicit disables for `unix.API` and `unix.Vfork`, and absence of `osx`/`security`. Integration role: platform-specific analyzer default policy regression test. Risk/study note: changes in analyzer defaults can easily leak here even if the driver code is otherwise correct.

## `sources/llvm-project/clang/test/Driver/ps4-ps5-cpu-defaults.cpp`
Purpose: verifies default CPU selection for console targets. Important symbols are `"-target-cpu" "btver2"` for PS4 and `"-target-cpu" "znver2"` for PS5, plus explicit absence of `-tune-cpu`. Integration role: ensures platform toolchains pin actual CPU models instead of generic tuning. Risk/study note: compact but ABI/perf relevant because default CPU changes affect generated code.

## `sources/llvm-project/clang/test/Driver/ps4-ps5-header-search.c`
Purpose: tests PS4/PS5 SDK header search layout from environment and `-isysroot`. Important configuration is use of `SCE_ORBIS_SDK_DIR` / `SCE_PROSPERO_SDK_DIR`, expectation of `target/include` and `target/include_common`, and negative check for `/usr/include`. Integration role: regression coverage for console SDK header isolation. Risk/study note: path layout assumptions are explicit and platform-specific.

## `sources/llvm-project/clang/test/Driver/ps4-ps5-linker-non-win.c`
Purpose: verifies non-Windows linker executable selection for PS4/PS5. Important mechanics are synthetic `orbis-ld` and `prospero-lld` on `PATH`, shared-linking passthrough, and rejection of `-fuse-ld=gold` with a target-specific error. Integration role: locks console toolchain linker naming and disallows user linker substitution. Risk/study note: useful for studying hardwired toolchain behavior separate from generic ELF flows.

## `sources/llvm-project/clang/test/Driver/ps4-ps5-linker-win.c`
Purpose: Windows counterpart to the previous linker-selection test. Important differences are `.exe` filenames, semicolon-separated `PATH`, slash-tolerant `FileCheck` regexes, and the same `-fuse-ld` rejection. Integration role: ensures identical policy across host OSes while accounting for Windows path syntax. Risk/study note: host-path normalization is the main portability concern.

## `sources/llvm-project/clang/test/Driver/ps4-ps5-relax-relocations.c`
Purpose: checks default and explicit handling of `-Wa,-mrelax-relocations=...` for PS4 and PS5 in both compiled and pure-assembler modes. Important expectations are that no relax-relocation flag is emitted by default or for `yes`, while `no` is preserved. Integration role: captures console-specific assembler-flag normalization. Risk/study note: negative matching is central here; accidental default emission would break many checks.

## `sources/llvm-project/clang/test/Driver/ps4-ps5-runtime-flags.c`
Purpose: validates which profiling runtime is linked on PS4 versus PS5 under many profiling flag combinations. Important symbols are `--dependent-lib=libclang_rt.profile-x86_64.a` for PS4 and `--dependent-lib=libclang_rt.profile_nosubmission.a` for PS5, with many toggling cases for `--coverage`, `-fprofile-arcs`, `-fprofile-generate`, `-fprofile-instr-generate`, and `-fcs-profile-generate`. Integration role: regression suite for runtime-library selection logic under overlapping profiling modes. Risk/study note: precedence/last-option-wins behavior is the subtle part.

## `sources/llvm-project/clang/test/Driver/ps4-ps5-toolchain.c`
Purpose: miscellaneous console toolchain regression coverage. Important expectations are unconditional `-ffunction-sections`, `-fdata-sections`, `-fdeclspec`, successful acceptance of `-flto`, and PS5 jump-table-size section emission via both CC1 and plugin options. Integration role: bundles several platform defaults that affect object layout and linker-plugin behavior. Risk/study note: this is a “policy snapshot” file rather than a single-feature test.

## `sources/llvm-project/clang/test/Driver/ps4-ps5-visibility-dllstorageclass.c`
Purpose: tests the PS4/PS5 defaults and override semantics for `-fvisibility-from-dllstorageclass` and its companion per-storage-class flags. Important configuration includes macro-based lit `DEFINE/REDEFINE` reuse, different defaults for PS4 vs PS5 (`hidden/default` versus `keep/keep` in some positions), unused-argument warnings when the master mode is disabled, and last-option-wins behavior when explicit visibility values are repeated. Integration role: encodes console ABI policy for DLL-storageclass-driven symbol visibility. Risk/study note: this file is dense but valuable for understanding how driver options gate subordinate options.

## `sources/llvm-project/clang/test/Driver/ps4-sdk-root.c`
Purpose: validates PS4 SDK root existence checks, warning suppression rules, and interaction with user-controlled include/sysroot options. Important symbols/configuration are `SCE_ORBIS_SDK_DIR`, `-Winvalid-or-nonexistent-directory`, `-c/-S/-E/-emit-ast`, `-nostdinc/-nostdlibinc`, `--sysroot`, `-isysroot`, ThinLTO `-fthinlto-index=`, and warnings for missing headers, libraries, or nonexistent sysroots. Integration role: regression coverage for a fairly opinionated platform SDK-discovery workflow. Risk/study note: this file is the clearest source in the prompt for PS4-specific diagnostic policy.

## `sources/llvm-project/clang/test/Driver/ps4ps5base.c`
Purpose: ensures PS4/PS5 always compile with `-fno-use-init-array` and reject `-fuse-init-array`. Important checks are unconditional emission of `-fno-use-init-array`, absence of the opposite flag, and target-specific unsupported-option diagnostics. Integration role: locks in a console ABI rule about constructor section format. Risk/study note: small but ABI-critical, since `.init_array` support would affect binary startup conventions.
