## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-armv9.2-a.c`
Purpose: golden driver test for `--print-enabled-extensions` on `-march=armv9.2-a`. Important config is `REQUIRES: aarch64-registered-target` plus `FileCheck --strict-whitespace --implicit-check-not=FEAT_`; the expected set is a broad architectural baseline with AMU, BTI, BF16, RME, SVE/SVE2, virtualization, tracing, and speculation controls. Integration role: verifies architecture-name to feature-set expansion, not codegen. Risk/study: brittle to feature ordering and description text; useful baseline for later `armv9.x` deltas.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-armv9.3-a.c`
Purpose: same driver surface as `armv9.2-a`, but for `-march=armv9.3-a`. Notable visible deltas are `FEAT_HBC`, `FEAT_MOPS`, and `FEAT_NMI, FEAT_GICv3_NMI`, so this file specifically guards the newer architectural aggregation. Integration role is architectural regression coverage. Risk/study: if the driver changes output formatting or if v9.3 inheritance shifts, this test will churn immediately.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-armv9.4-a.c`
Purpose: golden output for `-march=armv9.4-a`. Important added symbols over the earlier files are `FEAT_CHK`, `FEAT_CLRBHB`, `FEAT_CSSC`, `FEAT_PRFMSLC`, `FEAT_RASv2`, `FEAT_SPECRES2`, and `FEAT_SVE2p1`; dependencies remain lit + `FileCheck` strict whitespace/negative matching. Integration role: confirms the driver’s architecture profile table includes newer Armv8.9-A and v9.4-derived features. Risk/study: high sensitivity to renamed feature descriptions and to inheritance edits in the target database.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-armv9.5-a.c`
Purpose: extends the architecture-profile ladder to `-march=armv9.5-a`. The visible new checks are `FEAT_CPA`, `FEAT_FAMINMAX`, and `FEAT_LUT`, on top of the already broad v9.4 set. Integration role: catches profile-regression bugs when new Armv9.5 capabilities are wired into the driver. Risk/study: concise delta file; compare directly against `armv9.4-a` to see what the driver considers the v9.5 increment.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-c1-nano.c`
Purpose: CPU-name mapping test for `-mcpu=c1-nano`. Important expected features include CHK/CLRBHB, FPAC/FHM, `LRCPC3`, `MTE/MTE2`, `SME/SME2`, `SPECRES2`, and `SVE_BitPerm`, but no `SPE` line in this visible output; dependencies are standard AArch64 target registration and `FileCheck`. Integration role: validates this vendor CPU model expands to a modern feature-rich set. Risk/study: vendor CPU tables are easy to accidentally diverge from sibling models.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-c1-premium.c`
Purpose: driver golden file for `-mcpu=c1-premium`. Compared with `c1-nano`, the visible addition is profiling support via `FEAT_SPE` and `FEAT_SPEv1p2`, while the rest of the broad SME/SVE/MTE-heavy set stays similar. Integration role: ensures premium SKU naming resolves to the intended feature superset. Risk/study: currently very close to `c1-pro` and `c1-ultra`, so differences must be intentional and small.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-c1-pro.c`
Purpose: same class of CPU mapping test, for `-mcpu=c1-pro`. The checked output matches the premium-style set in this prompt, including `SPE`, `SPEv1p2`, `SME`, `SME2`, `LRCPC3`, and `SPECRES2`, so the file guards against accidental per-model drift. Integration role: regression coverage for CPU-name aliases/variants. Risk/study: visible duplication with sibling `c1-*` files suggests the primary value is name-to-table coverage.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-c1-ultra.c`
Purpose: CPU mapping golden file for `-mcpu=c1-ultra`. Visible expectations are again the premium/pro-style server feature set with `SPE`, `SME/SME2`, `MTE`, `LRCPC3`, `SVE2`, and `SPECRES2`; dependencies are the standard lit/FileCheck harness. Integration role: confirms this model name is accepted and prints the same current extension table. Risk/study: if the implementation later differentiates ultra from pro/premium, this file will need explicit delta coverage.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-carmel.c`
Purpose: tests an older/custom CPU model via `-mcpu=carmel`. Important checked features are a much smaller set: AES/PMULL, CRC32, DPB, FP16, LOR/LSE, PAN/PAN2, RAS/RDM, SHA1/SHA256, UAO, and VHE. Integration role: keeps older vendor cores from silently inheriting newer features. Risk/study: the negative `FEAT_` check matters here because omissions are as important as inclusions.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a320.c`
Purpose: CPU-name test for `-mcpu=cortex-a320`. The expected set is modern and broad, including `AMUv1p1`, `ECV`, `ETE`, `FGT`, `HCX`, `MTE`, `SVE/SVE2/SVE_BitPerm`, `WFxT`, and `XS`, but no `SPE` in the visible list. Integration role: validates Arm’s newer small-core definition in the driver tables. Risk/study: compare with `cortex-a510` and `cortex-a520` to see incremental platform feature growth.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a34.c`
Purpose: minimal CPU mapping test for `-mcpu=cortex-a34`. Only AES/PMULL, AdvSIMD, CRC32, FP, PMUv3, and SHA1/SHA256 are expected, making it a compact sanity check for an older baseline core. Integration role: prevents feature creep in older Cortex mappings. Risk/study: almost all value is in the omissions.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a35.c`
Purpose: same minimal-style test for `-mcpu=cortex-a35`. The visible output matches `cortex-a34`, so this file mainly verifies the separate CPU name resolves to the same current baseline feature list. Integration role: per-name regression coverage. Risk/study: duplicated goldens can hide opportunities for shared parametrization, but they make name-level breakage obvious.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a510.c`
Purpose: CPU mapping test for `-mcpu=cortex-a510`. Notable features are `AMUv1`, BF16, BTI, ETE, FPAC, `I8MM`, `MPAM`, `MTE/MTE2`, `NV/NV2`, and `SVE/SVE2/SVE_BitPerm`, but no `AMUv1p1`, `ECV`, `FGT`, or `HCX`. Integration role: anchors an earlier Armv9 little-core feature profile. Risk/study: good comparison point for `cortex-a520`.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a520.c`
Purpose: updated little-core test for `-mcpu=cortex-a520`. Visible deltas from `a510` include `AMUv1p1`, `ECV`, `FGT`, `HCX`, `WFxT`, and `XS`, making it a fuller modern profile while still lacking visible `SPE`. Integration role: checks newer CPU-table inheritance. Risk/study: small architectural deltas can be easy to miss without this kind of golden file.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a520ae.c`
Purpose: AE variant coverage for `-mcpu=cortex-a520ae`. The visible output matches `cortex-a520`, so the file primarily proves the AE model name maps to the same current extension set under the driver printer. Integration role: per-model acceptance and regression guard. Risk/study: if AE-specific differences ever appear, this file is where that divergence becomes explicit.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a53.c`
Purpose: classic baseline CPU mapping for `-mcpu=cortex-a53`. Checked symbols are only AES/PMULL, AdvSIMD, CRC32, FP, PMUv3, and SHA1/SHA256. Integration role: sanity coverage for an early Cortex-A core. Risk/study: a good reminder that the driver’s feature printer is intentionally conservative for old CPUs.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a55.c`
Purpose: medium-generation little-core test for `-mcpu=cortex-a55`. The expected set adds DPB, DotProd, FP16, LOR/LRCPC/LSE, PAN/PAN2, RAS/RDM, UAO, and VHE on top of the crypto/FP baseline. Integration role: captures the shift from simple Armv8.0-era cores to feature-richer Armv8.2/8.4 profiles. Risk/study: direct precursor for later A65/A75-style files.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a57.c`
Purpose: CPU mapping regression test for `-mcpu=cortex-a57`. The output is the same minimal crypto/FP/PMU baseline seen in several older cores, confirming no later Armv8.1+ features are printed here. Integration role: protects a historically important big-core mapping. Risk/study: useful as a contrast against later `a75+` files.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a65.c`
Purpose: CPU-name test for `-mcpu=cortex-a65`. It looks like the `a55`-class set plus speculation control via `FEAT_SSBS, FEAT_SSBS2`, while still carrying DPB, DotProd, FP16, LRCPC, LSE, PAN, RAS, UAO, and VHE. Integration role: catches the exact point where SSBS enters this lineage. Risk/study: compare to `a65ae` and `a75`.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a65ae.c`
Purpose: AE variant check for `-mcpu=cortex-a65ae`. The visible feature set matches `cortex-a65`, including `SSBS`, so this file mostly validates model-name resolution rather than a distinct feature profile. Integration role: separate regression coverage for the AE spelling. Risk/study: useful if future AE tuning diverges from the non-AE core.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a710.c`
Purpose: modern big-core test for `-mcpu=cortex-a710`. Important expected features include `AMUv1`, BF16, BTI, ETE, FPAC, `I8MM`, `MPAM`, `MTE/MTE2`, `NV/NV2`, `SVE/SVE2/SVE_BitPerm`, and speculation controls, but not visible `SPE` or `ECV/FGT/HCX`. Integration role: establishes a modern Armv9 big-core baseline. Risk/study: sits between older `a78`-class CPUs and later `a720`-class profiles.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a715.c`
Purpose: successor big-core test for `-mcpu=cortex-a715`. Relative to `a710`, the visible standout is `FEAT_SPE`, while the rest of the BF16/BTI/MTE/SVE2-heavy profile remains similar. Integration role: guards the addition of statistical profiling support in this CPU definition. Risk/study: good single-delta comparison against `a710`.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a72.c`
Purpose: old-generation big-core golden file for `-mcpu=cortex-a72`. The expected output is minimal: AES/PMULL, AdvSIMD, CRC32, FP, PMUv3, and SHA1/SHA256. Integration role: keeps older Cortex-A big cores from accidentally inheriting new features. Risk/study: mostly an omission test.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a720.c`
Purpose: newer big-core test for `-mcpu=cortex-a720`. Visible deltas over `a715` include `AMUv1p1`, `ECV`, `FGT`, `HCX`, `SPEv1p2`, `WFxT`, and `XS`, while retaining BF16/BTI/MTE/SVE2 and other modern facilities. Integration role: validates a newer Armv9.2+/8.7+ style aggregation. Risk/study: one of the clearest CPU-to-CPU feature growth steps in this subset.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a720ae.c`
Purpose: AE variant check for `-mcpu=cortex-a720ae`. The visible output matches `cortex-a720`, so the file mainly ensures the AE model name prints the same extension table. Integration role: regression coverage at the naming layer. Risk/study: duplicated golden output is acceptable here because the interface under test is the CPU selector.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a725.c`
Purpose: CPU mapping test for `-mcpu=cortex-a725`. In this prompt it is feature-identical to `cortex-a720`, including `AMUv1p1`, `ECV`, `FGT`, `HCX`, `SPEv1p2`, `WFxT`, and `XS`, so the main value is protecting the newer CPU-name entry. Integration role: ensures the driver recognizes the model and prints the expected modern feature set. Risk/study: if the real hardware model is later differentiated, this file will need a delta rather than a clone.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a73.c`
Purpose: classic CPU mapping test for `-mcpu=cortex-a73`. The checked set is the same minimal crypto/FP/PMU baseline seen in other older Cortex-A files. Integration role: protects legacy CPU naming and feature expectations. Risk/study: almost entirely about ensuring absent features stay absent.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a75.c`
Purpose: transition-generation big-core test for `-mcpu=cortex-a75`. The expected output includes DPB, DotProd, FP16, LOR/LRCPC/LSE, PAN/PAN2, RAS/RDM, UAO, and VHE, but not later SSBS or profiling features. Integration role: anchors an Armv8.2/8.4-ish midpoint in the Cortex lineage. Risk/study: compare with `a76` to see the addition of speculation controls.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a76.c`
Purpose: CPU mapping test for `-mcpu=cortex-a76`. It is close to `a75` but explicitly adds `FEAT_SSBS, FEAT_SSBS2`, making this a precise regression check for speculation-mitigation support. Integration role: keeps the driver’s per-core feature table honest. Risk/study: small deltas like this are where accidental table regressions often show up.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a76ae.c`
Purpose: AE variant golden file for `-mcpu=cortex-a76ae`. The visible output is the same as `cortex-a76`, including `SSBS`, so it primarily verifies name handling rather than a new feature combination. Integration role: per-CPU regression coverage. Risk/study: if AE-specific extensions were ever introduced, this file would surface that change.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a77.c`
Purpose: CPU-name test for `-mcpu=cortex-a77`. The expected set mirrors `a76` in this prompt, including DPB, DotProd, FP16, LRCPC/LSE, RAS/RDM, `SSBS`, UAO, and VHE. Integration role: protects the mapping for a later big-core generation without assuming newer v9 features. Risk/study: useful as a pre-`a78`/`x1` comparison point.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a78.c`
Purpose: CPU mapping test for `-mcpu=cortex-a78`. The visible delta over `a77` is `FEAT_SPE`, while the rest of the feature set remains in the same Armv8.x family with crypto, FP16, DPB, DotProd, RAS, `SSBS`, UAO, and VHE. Integration role: guards the introduction of profiling support for this core. Risk/study: good comparison file for `a78ae` and `x1`.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a78ae.c`
Purpose: AE variant test for `-mcpu=cortex-a78ae`. It matches `cortex-a78` in the visible prompt, including `SPE`, so it mostly validates the CPU spelling and table lookup. Integration role: regression coverage for a separate model name. Risk/study: as with other AE files, current sameness is itself informative.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a78c.c`
Purpose: specialized CPU mapping test for `-mcpu=cortex-a78c`. Notable features beyond the older `a78`-class baseline are `FEAT_FlagM`, `FEAT_LRCPC2`, `FEAT_LSE2`, and `FEAT_PAuth`, producing a non-monotonic, CPU-specific combination. Integration role: proves the driver handles customized feature mixes, not just simple generation inheritance. Risk/study: one of the more interesting files because the deltas are selective rather than purely additive-by-generation.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-r82.c`
Purpose: real-time core test for `-mcpu=cortex-r82`. The checked output is unusual: it has AdvSIMD, CRC32, many control/memory features (`CSV2_2`, `DIT`, `DPB2`, `LRCPC2`, `SEL2`, `SPECRES`, `TLBIOS/TLBIRANGE`, `TRF`) plus FP16/FPAC, but no visible AES/SHA or SVE. Integration role: guards a non-application-core profile in the same driver surface. Risk/study: especially dependent on `implicit-check-not=FEAT_` because absence of crypto/vector extensions is meaningful.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-r82ae.c`
Purpose: AE variant coverage for `-mcpu=cortex-r82ae`. The visible feature list matches `cortex-r82`, so the file ensures the alternative CPU name prints the same real-time-oriented extension set. Integration role: protects target-name coverage. Risk/study: useful if the implementation ever splits safety/AE features from the base R82 profile.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-x1.c`
Purpose: performance-core test for `-mcpu=cortex-x1`. The expected set is older high-end Armv8.x: crypto, DPB, DotProd, FP16, LOR/LRCPC/LSE, PMUv3, RAS/RDM, `SPE`, `SSBS`, UAO, and VHE, but without the broader v9-era BF16/BTI/MTE/SVE2 stack. Integration role: anchors the X-line before the Armv9 transition. Risk/study: compare against `x1c` and `x2`.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-x1c.c`
Purpose: variant test for `-mcpu=cortex-x1c`. Compared with `x1`, it visibly adds `FEAT_FlagM`, `FEAT_LRCPC2`, `FEAT_LSE2`, and `FEAT_PAuth`, while retaining `SPE` and the established Armv8.x performance-core baseline. Integration role: guards a tuned/customized X1 derivative mapping. Risk/study: another example where the CPU table is not just a generation alias.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-x2.c`
Purpose: Armv9-era performance-core test for `-mcpu=cortex-x2`. Important features include `AMUv1`, BF16, BTI, ETE, FPAC, `I8MM`, `MPAM`, `MTE/MTE2`, `NV/NV2`, `SVE/SVE2/SVE_BitPerm`, and speculation controls, with no visible `SPE`. Integration role: marks the X-line transition to the richer v9 feature family. Risk/study: useful baseline before `x3` and `x4`.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-x3.c`
Purpose: performance-core test for `-mcpu=cortex-x3`. It largely matches `x2` but explicitly includes `FEAT_SPE`, making profiling support the key visible delta. Integration role: guards a small but important per-core feature addition. Risk/study: single-delta comparison against `x2` is straightforward and valuable.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-x4.c`
Purpose: newer performance-core test for `-mcpu=cortex-x4`. Visible additions over `x3` include `AMUv1p1`, `ECV`, `FGT`, `HCX`, `SPEv1p2`, `WFxT`, and `XS`, while keeping the BF16/BTI/MTE/SVE2 modern baseline. Integration role: validates a newer high-end Arm core profile in the driver tables. Risk/study: compare directly with `x925`, which is identical in this prompt.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-x925.c`
Purpose: CPU-name test for `-mcpu=cortex-x925`. The checked output is identical here to `cortex-x4`, including `AMUv1p1`, `ECV`, `FGT`, `HCX`, `SPEv1p2`, `WFxT`, and `XS`, so the main job is protecting the new name entry. Integration role: regression coverage for CPU recognition and feature printing. Risk/study: if this model later gains unique extensions, the clone will become a delta file.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-exynos-m3.c`
Purpose: vendor CPU mapping test for `-mcpu=exynos-m3`. The visible feature set is minimal and classic: AES/PMULL, AdvSIMD, CRC32, FP, PMUv3, and SHA1/SHA256. Integration role: ensures older Samsung core mappings stay conservative. Risk/study: absence of later Armv8.1+ features is the main contract.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-exynos-m4.c`
Purpose: vendor CPU test for `-mcpu=exynos-m4`. This profile steps up to DPB, DotProd, FP16, LOR, LSE, PAN/PAN2, RAS/RDM, UAO, and VHE, but notably does not show `LRCPC` in the visible list. Integration role: captures Samsung’s mid-generation feature mix. Risk/study: compare against `exynos-m5` to see that the visible output is currently identical.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-exynos-m5.c`
Purpose: vendor CPU mapping test for `-mcpu=exynos-m5`. The visible extension set matches `exynos-m4`, covering DPB, DotProd, FP16, LOR/LSE, PAN, RAS/RDM, UAO, and VHE on top of crypto/FP basics. Integration role: separate regression coverage for the CPU name even when the feature table is currently shared. Risk/study: duplicated output implies the lookup path, not the delta, is under test.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-falkor.c`
Purpose: custom vendor core test for `-mcpu=falkor`. The expected features are modest: AES/PMULL, AdvSIMD, CRC32, FP, PMUv3, `RDM`, and SHA1/SHA256, without the wider Armv8.1+ memory/control set. Integration role: prevents silent feature inflation for Qualcomm’s older core definition. Risk/study: useful example of a sparse custom-core profile.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-fujitsu-monaka.c`
Purpose: richest CPU mapping test in this subset, for `-mcpu=fujitsu-monaka`. Important symbols include rare or high-end features such as `FP8`, `FP8DOT2`, `FP8DOT4`, `FP8FMA`, `LS64/LS64_V/LS64_ACCDATA`, `LUT`, `MEC`, `RME`, `RNG`, `SHA3/SHA512`, `SM3/SM4`, and SVE crypto extensions, on top of a very broad modern baseline. Integration role: stress-tests the feature printer against a large vendor-specific superset. Risk/study: extremely brittle to table changes, but excellent for learning uncommon `FEAT_*` names supported by the driver.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-gb10.c`
Purpose: high-end vendor CPU test for `-mcpu=gb10`. The profile is broad and modern, with AMU, BF16, BTI, ECV/FGT/HCX, MTE, SVE2, SHA3/SHA512, SM3/SM4, SVE crypto extensions, `SPEv1p2`, `WFxT`, and `XS`, but it lacks the Monaka-only FP8/LS64/LUT/MEC/RME items visible above. Integration role: validates a large but distinct vendor feature superset. Risk/study: best studied as “Monaka minus a few bleeding-edge features.”

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-generic.c`
Purpose: sanity test for `-mcpu=generic`. Only `FEAT_AdvSIMD`, `FEAT_ETE`, `FEAT_FP`, and `FEAT_TRBE` are expected, making this the conservative default-driver profile in the prompt. Integration role: checks the non-specific AArch64 default path rather than a named CPU or architecture revision. Risk/study: the inclusion of `ETE`/`TRBE` is notable and worth remembering when interpreting “generic.”

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-grace.c`
Purpose: combined CPU and native-detection test for `-mcpu=grace`, plus `-mcpu=native` and `-march=native` under an `LLVM_CPUINFO` fixture. Important dependencies are stronger here: `REQUIRES: aarch64-registered-target,aarch64-host,system-linux`, the external cpuinfo input, and extra `-###` checks proving native detection lowers to `-target-cpu neoverse-v2`; the printed features form a broad server profile with SVE2, SVE crypto, MTE, `SPE`, and modern control/security extensions. Integration role: ties feature printing to host CPU detection logic, not just static tables. Risk/study: this is one of the highest-integration tests in the set because it exercises host/native plumbing and driver lowering.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-kryo.c`
Purpose: vendor CPU mapping test for `-mcpu=kryo`. The expected set is minimal and familiar: AES/PMULL, AdvSIMD, CRC32, FP, PMUv3, and SHA1/SHA256. Integration role: ensures this name remains accepted and conservative. Risk/study: mostly valuable as a lookup/alias regression test.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-neoverse-512tvb.c`
Purpose: server-oriented CPU mapping test for `-mcpu=neoverse-512tvb`. The visible profile includes AMUv1, BF16, DPB2, FCMA/FHM/FPAC, `I8MM`, `MPAM`, `NV/NV2`, `RNG`, `SHA3/SHA512`, `SM3/SM4`, `SPE`, and `SVE`, but notably no `SVE2` in this output. Integration role: verifies a specialized Neoverse configuration rather than a generic family baseline. Risk/study: non-obvious mix of high-end scalar/crypto features with only first-generation SVE makes this file worth extra attention.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-neoverse-e1.c`
Purpose: Neoverse edge/core test for `-mcpu=neoverse-e1`. It resembles an `a55`-class profile with DPB, DotProd, FP16, LOR/LRCPC/LSE, PAN/PAN2, RAS/RDM, `SSBS`, UAO, and VHE on top of the crypto/FP base. Integration role: anchors a smaller server/edge CPU mapping. Risk/study: good comparison point for `neoverse-n1`, which adds profiling.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-neoverse-n1.c`
Purpose: server-core mapping test for `-mcpu=neoverse-n1`. The visible output matches the `e1`-style baseline but adds `FEAT_SPE`, so profiling support is the key delta under test. Integration role: protects a widely used server CPU definition. Risk/study: simple enough to serve as an easy-read Neoverse baseline.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-neoverse-n2.c`
Purpose: modern server-core test for `-mcpu=neoverse-n2`. Important features include `AMUv1`, BF16, BTI, ETE, FPAC, `I8MM`, `MPAM`, `MTE/MTE2`, `NV/NV2`, `SVE/SVE2/SVE_BitPerm`, and speculation controls, but not visible `AMUv1p1`, `ECV`, `FGT`, `HCX`, or `SPE`. Integration role: anchors a modern Neoverse baseline before the `n3` expansion. Risk/study: essentially the server analogue of the `x2`/`a710` profile.

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-neoverse-n3.c`
Purpose: newer server-core test for `-mcpu=neoverse-n3`. Relative to `n2`, visible additions include `AMUv1p1`, `ECV`, `FGT`, `HCX`, `RNG`, `SPE`, `SPEv1p2`, `WFxT`, and `XS`, on top of the already broad SVE2/MTE/BF16 baseline. Integration role: validates a newer Neoverse feature aggregation in the driver. Risk/study: strong end-state comparison target for understanding how modern server profiles grow from `n1` through `n3`.
