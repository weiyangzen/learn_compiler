## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZScheduleZ14.td`

Purpose: TableGen machine-scheduling model for the SystemZ z14 CPU. It drives post-RA scheduling and instruction-cost heuristics by assigning decoder grouping, latency, and execution resources to regex-matched instruction names.

Important symbols/configuration:
- `Z14Model : SchedMachineModel` sets `UnsupportedFeatures = Arch12UnsupportedFeatures.List`, `IssueWidth = 6`, `MicroOpBufferSize = 60`, `LoadLatency = 1`, `PostRAScheduler = 1`, `MispredictPenalty = 20`.
- Decoder/grouping writes: `NormalGr`, `BeginGroup`, `EndGroup`, `Cracked`, `GroupAlone`, `GroupAlone2`, `GroupAlone3`.
- Latency helpers: `ReadAdvance<RegReadAdv, 4>`, `LSULatency` with `Latency = 4`, and generated `WLat1`..`WLat30`.
- Resources: `Z14_FXaUnit`, `Z14_FXbUnit`, `Z14_LSUnit`, `Z14_VecUnit`, blocking `Z14_VecFPdUnit`, `Z14_VBUnit`, `Z14_MCD`; exported via `WriteRes` names like `FXa`, `FXb`, `LSU`, `VecBF`, `VecDF`, `VecDFX`, `VecMul`, `VecStr`, `VecXsPm`, `VecFPd`, `VBU`, `MCD`.

Dependencies:
- LLVM TableGen scheduling constructs: `SchedMachineModel`, `ProcResource`, `WriteRes`, `ReadAdvance`, `InstRW`, `SchedWrite`, `instregex`, `!cast`.
- Visible coupling to external feature lists and predeclared `SchedWrite` names such as `WLat1LSU`, `WLat2LSU`, `VecDF2`, `FXa2`, etc., which must exist elsewhere in the SystemZ backend.

Integration role:
- Central per-CPU schedule database for SystemZ backend instruction selection aftermath: maps mnemonic regexes to execution resources for integer, branch, load/store, atomic, FP/HFP/DFP, vector, and privileged/system instructions.
- Uses regex coverage rather than per-op explicit entries, so one rule often covers instruction families and asm/pseudo spellings.

Risks:
- Regex overlap/order sensitivity can silently reclassify instructions if names evolve.
- Many privileged/string/assist instructions are approximated with coarse `WLat30`/`MCD`, so cost modeling is intentionally blunt.
- `LoadLatency = 1` is not the effective load model here; `LSULatency = 4` and `WLat*LSU` do the real work, which is easy to miss.
- Pseudo exclusions are comment-based; new pseudos expanded later than expected would need explicit modeling.

Study notes:
- Read top-down: model constants, grouping rules, generated latency/resource aliases, then `InstRW` categories.
- z14 is the baseline in this subset: no combined logical `*RK` ops, no `MVCRL`, no newer vector byte-swap/string/NNP additions visible in later files.
- `MCD` marks long/complex instructions that also force standalone decoder grouping.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZScheduleZ15.td`

Purpose: z15-specific successor of the z14 schedule model, preserving the same structure while updating coverage and many latencies for newer instructions and faster FP/vector behavior.

Important symbols/configuration:
- `Z15Model` keeps the same core machine parameters as z14 but switches to `UnsupportedFeatures = Arch13UnsupportedFeatures.List`.
- Core helper/resource definitions are structurally identical to z14: same issue width, queue size, grouping writes, `RegReadAdv`, `LSULatency`, `WLat1..30`, and unit families.
- New visible instruction coverage includes `MVCRL`, `SELR*`, combined logical integer ops like `NCGRK`/`OCGRK`/`NNGRK`/`NOGRK`/`NOTGR`/`NXGRK`, extra message-security `KDSA`, more system-complex ops like `SORTL` and `DFLTCC`, vector byte-swap/load-store families (`VLBR*`, `VLEBR*`, `VSTBR*`, `VSTER*`), extra vector shifts (`VSLD`, `VSRD`), and vector string ops `VSTRS*`.
- Several FP/HFP/vector FP latencies are visibly reduced versus z14, especially many `VecBF`-backed conversions/arithmetic moving from 7/8-cycle style costs to 6/7-cycle style costs.

Dependencies:
- Same LLVM TableGen infrastructure and same reliance on external shared `SchedWrite`/feature declarations.
- Still regex-driven over instruction names, so it depends on SystemZ mnemonic naming stability.

Integration role:
- Per-subtarget schedule override for z15; enables the same backend machinery as z14 but with refined costs and expanded opcode-family support for Arch13-era instructions.
- Important for cost-sensitive optimization passes because it distinguishes newly introduced instructions instead of inheriting z14 defaults.

Risks:
- The file is largely copy-forward from z14; drift bugs are possible when updating only some latency families or adding only some mnemonic variants.
- Coarse `WLat30`/`MCD` modeling remains common for complex/system/assist instructions, so backend heuristics may not distinguish them well.
- New regexes for combined logical ops and vector byte-swap families increase the chance of coverage gaps if naming differs from expected suffixes like `Opt`, `Asm.*`, or width letters.

Study notes:
- Best diff anchors versus z14: `Arch13UnsupportedFeatures`, `MVCRL`, `SELR*`, combined logical ops, `KDSA`, `SORTL`, `DFLTCC`, new vector byte-swap/load-store rules, and lower FP/vector latencies.
- `POPCNT(Opt)?` broadens coverage compared with z14’s plain `POPCNT`.
- Resource topology is unchanged; the main evolution is instruction-set coverage plus retuned latency assignments.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZScheduleZ16.td`

Purpose: z16 scheduling model, again using the same TableGen framework but extending instruction coverage further and introducing a second floating-point divide/sqrt resource timing class for faster short-format operations.

Important symbols/configuration:
- `Z16Model` changes only the feature gate to `UnsupportedFeatures = Arch14UnsupportedFeatures.List`; issue width, queue size, load latency, post-RA scheduling, and branch mispredict penalty remain the same.
- Structural helpers remain, but z16 adds `VecFPd20` on `Z16_VecFPdUnit` with `ReleaseAtCycles = [20]` beside the existing 30-cycle `VecFPd`.
- Some branch modeling changes: `B(R)?X(H|L).*` uses `[FXa2, FXb, GroupAlone]` rather than the z14/z15 two-`FXb` form.
- New visible coverage includes `NNPA`, NNP assist vector ops `VCFN`, `VCLFNL/H`, `VCRNF`, extra packed-decimal vector ops (`VSCH*P`, `VSCSHP`, `VCSPH`, `VCLZDP`, `VSRPR`, `VPKZR`, `VUPKZH`, `VUPKZL`), system ops `LBEAR`, `STBEAR`, `RDP`, `QPACI`, and broader `LPSW(E)?(Y)?`.
- Floating-point tuning uses the new 20-cycle class for selected scalar/vector/hfp single-precision divide and sqrt paths: e.g. `SQEBR`, `DEB`, `DEBR`, `SQER`, `DE`, `DER`, `WFDSB`, `WFSQSB`.

Dependencies:
- Same LLVM TableGen scheduling machinery and same external shared declarations as earlier files.
- Heavily depends on matching backend mnemonic spelling for new AI/NNP, packed-decimal, and system instructions.

Integration role:
- Arch14-era schedule specialization for SystemZ, especially important for newer AI/NNP and decimal/vector instructions and for distinguishing faster short FP divide/sqrt behavior from the generic 30-cycle path.
- Continues to be the instruction-family-to-resource bridge used by schedulers and cost heuristics.

Risks:
- `VecFPd20` introduces a second timing class on the same blocking unit; misclassification of instructions between `VecFPd` and `VecFPd20` would skew performance modeling noticeably.
- New system/assist instructions are still often modeled coarsely with `MCD`, which limits fidelity.
- Large regex surface keeps maintenance risk high; z16-specific additions are easy to miss when new mnemonics are added elsewhere.

Study notes:
- The defining z16 delta is not resource topology except for `VecFPd20`; it is targeted latency refinement plus new instruction-family coverage.
- Useful diff checkpoints versus z15: `VecFPd20`, `NNPA`, NNP vector ops, extra vector packed-decimal ops, `LBEAR`/`STBEAR`, `RDP`, `QPACI`, and shorter divide/sqrt schedules for selected FP/HFP/vector paths.
- When studying performance intent, focus on which ops still use `VecFPd` 30-cycle blocking versus the new 20-cycle class.
