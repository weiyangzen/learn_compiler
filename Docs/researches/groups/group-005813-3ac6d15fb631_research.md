## `sources/llvm-project/clang/test/Driver/mips-fsf.cpp`
- Purpose: exhaustive Clang driver regression matrix for the FSF-style MIPS GCC toolchain layout, checking both frontend include discovery and linker/sysroot selection under `-###`.
- Important symbols/configuration: `RUN:` lines invoke `--target=...`, `--gcc-toolchain=%S/Inputs/mips_fsf_tree`, `-stdlib=libstdc++`, and many MIPS mode switches; `FileCheck` prefixes encode endianness (`BE`/`EL`), float mode (`HF`/`SF`), ISA/ABI (`32`, `32R2`, `64`, `N32`, `64`), code mode (`mips16`, `micromips`), libc (`uclibc`), and NaN mode (`nan2008`).
- Dependencies: relies on `FileCheck`, Clang’s driver `-###` output stability, and the synthetic GCC/sysroot tree under `Inputs/mips_fsf_tree`; `[[TC]]` captures the discovered GCC libdir and is reused across include/lib/sysroot expectations.
- Integration role: validates the naming conventions Clang uses to map MIPS option combinations onto libstdc++ include suffixes, crt object directories, library search paths, sysroot subdirectories, and dynamic linker names.
- Risks: extremely large duplicated matrix is brittle to intentional output reshaping; failures may be noisy and hard to localize; defaults are encoded directly, including alias expectations that `mips32r3/r5` behave like `mips32r2` and `mips64r3/r5` like `mips64r2`.
- Study notes: the core pattern is “option tuple -> directory suffix”; notable suffix fragments include `/sof`, `/nan2008`, `/mips16`, `/micromips`, `/el`, `/uclibc`, `/64`, and `/mips64`, with linker name changes for `nan2008` and uClibc variants.

## `sources/llvm-project/clang/test/Driver/mips-gpopt-warning.c`
- Purpose: checks diagnostics for `-mgpopt` when used with ABI calls on `mips-mti-elf`.
- Important symbols/configuration: two cases distinguish implicit `-mabicalls` from explicit `-mabicalls`; `IMPLICIT` and `EXPLICIT` prefixes verify different warning wording.
- Dependencies: Clang driver diagnostics only; no codegen or linking.
- Integration role: protects user-facing warning quality around mutually incompatible MIPS small-data/global-pointer optimization settings.
- Risks: only warning text is covered; behavior beyond “ignored with warning” is not checked.
- Study notes: this test documents that the driver tracks whether `-mabicalls` came from target defaults or from the command line.

## `sources/llvm-project/clang/test/Driver/mips-ias-Wa.s`
- Purpose: verifies how MIPS-specific `-Wa,` assembler flags are translated into integrated assembler `-cc1as` target features.
- Important symbols/configuration: coverage includes `--trap/--break` toggling `use-tcc-in-div`, `-msoft-float/-mhard-float`, and a wide ISA list from `-mips1` through `-mips64r6`; mixed-option cases check override order.
- Dependencies: requires `-fintegrated-as` so options are consumed by Clang’s integrated assembler path instead of an external assembler.
- Integration role: ensures the driver preserves assembler-facing semantics when routing `-Wa,` options into LLVM target features.
- Risks: order-sensitive tests depend on exact feature emission order; arch override tests assume only the final effective ISA survives.
- Study notes: the mixed cases show “last option wins” behavior by asserting earlier ISA/features are absent or superseded.

## `sources/llvm-project/clang/test/Driver/mips-img-v2.cpp`
- Purpose: validates driver behavior for the IMG v2 MIPS toolchain layout, especially R6 multilib selection.
- Important symbols/configuration: cases span big/little endian, O32/N32/N64, hard vs soft float, and microMIPS; expected directory names encode full multilib identity such as `mips-r6-hard/lib32` or `micromipsel-r6-soft/lib`.
- Dependencies: `--gcc-toolchain=%S/Inputs/mips_img_v2_tree`, `-stdlib=libstdc++`, `FileCheck`, and synthetic sysroot/libstdc++ layouts.
- Integration role: checks that Clang resolves include paths, sysroots, crt objects, library search paths, and dynamic linker names according to IMG v2’s multilib naming scheme.
- Risks: tightly coupled to exact directory naming in the fake toolchain; only representative mode combinations are covered, not every possible R6 variant.
- Study notes: unlike the FSF matrix, the multilib key is a compact toolchain-specific token (`mips-r6-hard`, `mipsel-r6-soft`, `micromips-r6-hard`, etc.) reused consistently for include/lib/sysroot lookup.

## `sources/llvm-project/clang/test/Driver/mips-img.cpp`
- Purpose: regression tests for the older IMG MIPS toolchain layout under `-###`.
- Important symbols/configuration: covers `mips32r6` and `mips64r6` with big/little endian and N32/N64 ABIs; `[[TC]]` anchors GCC discovery, and `CHECK-*` prefixes assert different include suffixes and sysroot/libdir variants.
- Dependencies: synthetic `Inputs/mips_img_tree`, `FileCheck`, and libstdc++/sysroot layout assumptions.
- Integration role: verifies the driver’s older IMG multilib mapping, especially how endianness and 64-bit ABI choices alter include and linker paths.
- Risks: narrower than `mips-img-v2.cpp`; no float-mode or microMIPS coverage here, so regressions in those dimensions would be caught elsewhere or not at all.
- Study notes: path conventions are simpler than v2, using suffixes like `/el`, `/mips64r6`, and `/mips64r6/64` rather than the explicit `*-r6-hard` naming.

## `sources/llvm-project/clang/test/Driver/mips-indirect-branch.c`
- Purpose: negative-driver test for `-mindirect-jump=` validation on MIPS.
- Important symbols/configuration: asserts `hazard` is rejected for `mips32`, `micromips`, and `mips16`; also checks unknown value `retopline` produces an “unknown option” error.
- Dependencies: driver diagnostics only, using `not %clang ... -###`.
- Integration role: protects architectural gating and option parsing for MIPS indirect-branch hardening modes.
- Risks: only error paths are covered; no positive acceptance case is present for supported architectures/options.
- Study notes: the diagnostic mentions the effective architecture name, so this also exercises user-facing normalization of mode selection.

## `sources/llvm-project/clang/test/Driver/mips-integrated-as.s`
- Purpose: broad integrated-assembler conformance suite for MIPS driver option lowering.
- Important symbols/configuration: checks ABI lowering (`o32`, `eabi`, `n32`, `n64`), float mode, NaN mode, `mips16`, `micromips`, DSP/DSPR2/MSA, FP register models (`fp32`, `fpxx`, `fp64`, odd-spreg), `abicalls`, and `xgot`; many tests compare defaults against explicit enable/disable flags.
- Dependencies: `-fintegrated-as` and `FileCheck`; several cases compare generic, MTI, and IMG triples to validate shared vs toolchain-specific defaults.
- Integration role: serves as the main contract for how Clang converts MIPS frontend flags into `-cc1as` `-target-abi` and `-target-feature` arguments.
- Risks: one explicit FIXME notes known mismatch around default ABI selection for `mips64-linux-gnu -mips64`; many defaults are encoded textually, so backend feature naming changes would break numerous checks.
- Study notes: an important subtlety is implicit FPXX suppression under `-msoft-float` or `-msingle-float`, unless the user explicitly requests `-mfpxx`; the test also shows `+nooddspreg` travels with FPXX.

## `sources/llvm-project/clang/test/Driver/mips-mabs-warning.c`
- Purpose: validates warnings for unsupported `-mabs=` selections on incompatible MIPS CPUs.
- Important symbols/configuration: `REQUIRES: mips-registered-target`; `-mabs=2008` is rejected for `mips32`, and `-mabs=legacy` for `mips32r6`, both under `-Wunsupported-abs`.
- Dependencies: target registration plus driver/frontend diagnostics.
- Integration role: ensures architecture-sensitive absolute-addressing mode validation remains user-visible and specific.
- Risks: only two warning cases are covered; no positive acceptance tests for supported combinations.
- Study notes: the constraints imply an architectural split where older MIPS lacks 2008 mode and R6 lacks legacy mode.

## `sources/llvm-project/clang/test/Driver/mips-msa.c`
- Purpose: tests `-Wa,-mmsa` handling and unsupported-target diagnostics.
- Important symbols/configuration: `CHECK-MMSA` expects `-Wa,-mmsa` to surface as `-cc1 ... -mmsa`; `CHECK-NOMMSA` checks cancellation by `-Wa,-mno-msa`; `ERR` verifies x86_64 rejects both MIPS-only assembler options.
- Dependencies: driver option forwarding and `FileCheck`; no actual assembly.
- Integration role: guards cross-layer plumbing between assembler-style flags and Clang cc1 options for MSA enablement.
- Risks: `CHECK-NOMMSA-NOT: "-mssa"` appears to be a typo and does not actually assert absence of `-mmsa`, weakening that negative test.
- Study notes: this file is useful as a minimal example of `-Wa,` flags becoming plain cc1 feature flags rather than `-cc1as` target features.

## `sources/llvm-project/clang/test/Driver/mips-mti-linux.c`
- Purpose: validates driver/linker invocation for the GPL-free MIPS MTI Linux toolchain, using musl-style sysroots.
- Important symbols/configuration: `-no-canonical-prefixes`, `-rtlib=platform`, `-fuse-ld=ld`, and explicit `--sysroot`; big- and little-endian `mips32r2` hard-float cases check `ld.lld`, musl dynamic linker names, sysroot crt objects, and `libclang_rt.builtins-mips.a`.
- Dependencies: synthetic sysroot under `Inputs/mips_mti_linux/sysroot`; this test deliberately uses Clang’s runtime library path instead of GCC multilib probing.
- Integration role: ensures the non-GCC-style MTI Linux target picks the expected triple, sysroot subdirectory, musl loader, and compiler-rt builtins library.
- Risks: the file’s FIXME states `--sysroot` is not truly supported for this toolchain/triple, so the test locks in a partially artificial path construction.
- Study notes: unlike the GCC-toolchain tests, this one is centered on Clang/LLD/runtime integration rather than libstdc++ include multilib discovery.
