## `sources/llvm-project/llvm/lib/Target/ARM/ARMPredicates.td`
- Purpose: TableGen predicate catalog for ARM instruction selection, assembly matching, and per-function codegen decisions.
- Important symbols: architecture/version gates (`HasV4T` through `HasV8_7a`), feature gates (`HasNEON`, `HasCrypto`, `HasPACBTI`, `HasBF16`, `HasSB`, `HasCLRBHB`), mode/OS gates (`IsThumb`, `IsARM`, `IsMClass`, `IsWindows`, `IsMachO`), and per-function predicates under `RecomputePerFunction` (`UseMovt*`, `UseFPVMLx`, `SLSBLRMitigation`, endianness, `SignRetAddr`).
- Dependencies: almost every predicate delegates to `ARMSubtarget`, some also use `TM.Options`, `MachineFunction`, `ARMFunctionInfo`, and feature defs such as `FeatureVFP2_SP`, `ModeThumb`, `FeaturePACBTI`.
- Integration role: these names are the glue used by other `.td` files to enable/disable instructions, drive assembler diagnostics via `AssemblerPredicate`, and specialize scheduling/selection on function-local state.
- Risks and study notes: there are intentionally hardcoded predicates (`HasVirtualization : Predicate<"false">`, `UseNegativeImmediates : Predicate<"false">`) whose behavior comes only from assembler predicates or later plumbing; `RecomputePerFunction = 1` matters because some decisions depend on function attributes rather than the global subtarget.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMProcessors.td`
- Purpose: declares ARM CPU-family features and maps `-mcpu` names to feature bundles and scheduling models.
- Important symbols: `ProcNoItin` helper, family tags like `ProcA5`, `ProcA57`, `ProcM55`, `ProcExynos`, and concrete `Processor`/`ProcessorModel` entries such as `cortex-a9`, `cortex-m33`, `cortex-a57`, `cyclone`, `cortex-r52`.
- Dependencies: architecture feature defs (`ARMv7a`, `ARMv82a`, `ARMv9a`, etc.), per-core scheduler models (`CortexA8Model`, `CortexA57Model`, `SwiftModel`, `CortexM55Model`), and feature flags from elsewhere in the ARM backend.
- Integration role: central backend registry for CPU names, default features, and which scheduling model or old itinerary table each CPU uses.
- Risks and study notes: several entries explicitly reuse “similar/previous” scheduler models, so cost modeling is approximate by design; many modern CPUs use `ProcNoItin`, meaning feature selection is present even when detailed itinerary modeling is absent; the visible `cortex-a510` entry uses `ProcA710`, which is a notable mapping choice worth verifying in surrounding code/history.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMRegisterBankInfo.cpp`
- Purpose: manual GlobalISel register-bank mapping for ARM.
- Important symbols: `PartialMappingIdx`/`PartMappings` define 32-bit GPR, 32-bit SPR, and 64-bit DPR bank slices; `ValueMappings` encodes common 3-operand bank layouts; `ARMRegisterBankInfo::getInstrMapping` hardcodes mappings for many generic opcodes.
- Dependencies: generated `ARMGenRegisterBank.inc`, register-class IDs from generated ARM register info, `MachineRegisterInfo` type queries, `TargetOpcode`, and `ARMSubtarget` for VFP availability checks.
- Integration role: decides which register bank generic MIR values should live in before instruction selection; constructor also validates that the generated GPR bank covers the expected ARM register classes.
- Risks: heavily hand-written and size-specific; many opcodes assume only 32-bit or 64-bit types, some patterns are deliberately narrow (`G_SELECT`, `G_ICMP`, `G_MERGE_VALUES`, `G_UNMERGE_VALUES`), and unsupported cases return invalid mappings; integer ops are explicitly “abusing” GPR-only mapping for now.
- Study notes: non-generic instructions first try generated/default logic, but generic ops and `G_PHI` take the custom path; debug-only checks assert no FPR bank is used on subtargets without VFP2.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMRegisterBankInfo.h`
- Purpose: declaration wrapper around generated ARM register-bank metadata plus the target-specific override point.
- Important symbols: `ARMGenRegisterBankInfo` from `GET_TARGET_REGBANK_CLASS`, and final `ARMRegisterBankInfo` with constructor plus `getInstrMapping` override.
- Dependencies: `llvm/CodeGen/RegisterBankInfo.h` and generated `ARMGenRegisterBank.inc`.
- Integration role: public target-facing interface consumed by ARM GlobalISel code.
- Risks and study notes: almost all structure comes from generated code; the only visible target customization point is instruction mapping.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMRegisterBanks.td`
- Purpose: defines the ARM register banks used to generate register-bank metadata.
- Important symbols: `GPRRegBank` for `[GPR, GPRwithAPSR]` and `FPRRegBank` for `[HPR, SPR, DPR, QPR]`.
- Dependencies: register classes from `ARMRegisterInfo.td` and TableGen `RegisterBank` support.
- Integration role: feeds `ARMGenRegisterBank.inc`, which `ARMRegisterBankInfo` uses at runtime.
- Risks and study notes: bank partitioning is intentionally coarse; all scalar/vector FP classes collapse into one FPR bank, and status/control registers are not modeled as separate banks here.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMRegisterInfo.cpp`
- Purpose: minimal out-of-line definitions for `ARMRegisterInfo`.
- Important symbols: `ARMRegisterInfo::anchor()` and default constructor.
- Dependencies: `ARMRegisterInfo.h`.
- Integration role: provides a vtable anchor and compilation unit for the concrete register-info type.
- Risks and study notes: real register semantics are elsewhere (`ARMBaseRegisterInfo`, generated files, and `.td` definitions); this file is mostly linkage scaffolding.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMRegisterInfo.h`
- Purpose: declares the concrete ARM register-info class.
- Important symbols: `struct ARMRegisterInfo : public ARMBaseRegisterInfo`, `anchor()`, and constructor.
- Dependencies: `ARMBaseRegisterInfo.h`.
- Integration role: thin public type layer over shared ARM register-info infrastructure.
- Risks and study notes: no target logic is exposed here beyond class identity; behavior is inherited.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMRegisterInfo.td`
- Purpose: canonical ARM register-file description for TableGen, covering physical registers, subregister indices, register classes, tuples, alt allocation orders, and ABI/debug numbering.
- Important symbols: base classes `ARMReg`/`ARMFReg`; subreg indices (`qsub_*`, `dsub_*`, `ssub_*`, `gsub_*`); core registers `R0`-`PC`; FP/NEON/MVE-visible registers `S*`, `D*`, `Q*`, `VPR`; status/control registers (`CPSR`, `APSR_NZCV`, `FPSCR*`); and a large class set such as `GPR`, `GPRnopc`, `rGPR`, `SPR`, `DPR`, `QPR`, `GPRPair`, `DPair`, `QQPR`.
- Dependencies: `ARMSystemRegister.td`, TableGen register/class machinery, LLVM value types, and `ARMSubtarget` hooks used inside `AltOrderSelect`.
- Integration role: source of generated register info used by asm/disasm, register allocation, DWARF register numbering, calling convention plumbing, and tuple/pseudo-register handling.
- Risks: multiple comments show backend code depends on exact numbering/layout, especially consecutive subreg indices; several classes are assembly-only or non-allocatable despite sharing encodings with real regs (`APSR`, `ZR`, `VPR`); visible mismatches are worth scrutiny, notably `DQuadSpc` using `Tuples3DSpc` and `QQQQPR` being described as 512-bit while declared with size `256`.
- Study notes: allocation-order logic is performance-sensitive and subtarget-dependent, especially for Thumb1, stride-4 VFP preferences, and MVE-aware Q-register ordering.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMSLSHardening.cpp`
- Purpose: machine-function hardening pass for straight-line speculation on ARM, plus thunk insertion support for indirect-call mitigation.
- Important symbols: `ARMSLSHardening`, `insertSpeculationBarrier`, `hardenReturnsAndBRs`, `hardenIndirectCalls`, `ConvertIndirectCallToIndirectJump`, the `SLSBLRThunks` table, `SLSBLRThunkInserter`, and `ARMIndirectThunks`.
- Dependencies: `ARMInstrInfo`, `ARMSubtarget`, `IndirectThunks` support, machine IR builders, pass-registration macros, and helper predicates like `isIndirectCall` / `isIndirectControlFlowNotComingBack`.
- Integration role: when subtarget hardening flags are enabled, it inserts end-of-basic-block speculation barriers after returns/indirect branches and rewrites indirect calls into direct calls to mode/register-specific thunks that perform `BX rN` plus a barrier.
- Risks: correctness relies on earlier codegen invariants, especially that hardened indirect calls do not use `R12` or `LR`; barrier insertion asserts the predecessor is already an unconditional terminator/barrier and rejects Thumb1-only mode; thunk materialization can overproduce all register variants for a mode rather than only used ones.
- Study notes: the thunk rewrite carefully preserves implicit call operands and extra call metadata, and thunk bodies intentionally force the conservative ISB/DSB form instead of using `SB` opportunistically.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMSchedule.td`
- Purpose: shared ARM scheduling vocabulary and matching infrastructure, independent of any single core.
- Important symbols: abstract `SchedWrite`/`SchedRead` defs (`WriteALU`, `WriteMUL32`, `WriteFPDIV64`, `WriteVLD*`, etc.), `PredicateProlog`, scheduler predicates (`IsPredicated`, `IsCPSRDefined`, AM2/AM3/addressing-mode checks), `BranchWriteRes`, `CheckBranchForm`, and the long list of ARM/FP/NEON `InstrItinClass` names.
- Dependencies: `ARM_MC`, `ARM_AM`, `ARMBaseInstrInfo`, and `ARMSubtarget` through scheduler predicate hooks.
- Integration role: instruction definitions bind to these abstract writes/itineraries, then per-core schedule files alias them to concrete pipeline resources and latencies.
- Risks and study notes: this layer is intentionally abstract, so many real timing details are deferred; regex/predicate-based matching in downstream files depends on stable opcode naming and operand conventions.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMScheduleA57.td`
- Purpose: full Cortex-A57 scheduling model, including machine parameters, resource topology, predicate-specialized timing rules, and opcode-to-resource mappings.
- Important symbols: `CortexA57Model`, pipeline resources `A57UnitB/I/M/L/S/X/W/V`, many `InstRW` regex mappings, address-mode predicates, load/store writeback helpers (`A57WrBack*`), and aliases that bind common ARM schedule tokens to A57-specific resources.
- Dependencies: common scheduling abstractions from `ARMSchedule.td` and concrete `A57Write_*` blocks from `ARMScheduleA57WriteRes.td`.
- Integration role: selected by processor entries such as `cortex-a57`; drives machine scheduling, latency heuristics, and cost modeling for scalar, VFP, NEON, crypto, and memory operations.
- Risks: `CompleteModel = 1` is softened by `FullInstRWOverlapCheck = 0`, so completeness is asserted but overlap checking is relaxed; `IsR1P0AndLaterPred` is hardcoded to `FalsePred` in the visible file, so later-revision fast paths are disabled here; large regex-based opcode groupings are powerful but brittle if opcode naming changes.
- Study notes: the file is especially detailed around addressing-mode-dependent memory timings and multi-result/vector load-store instructions, so it is a key reference for backend performance behavior on A57-class cores.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMScheduleA57WriteRes.td`
- Purpose: reusable low-level `SchedWriteRes` inventory for Cortex-A57.
- Important symbols: the `A57Write_<lat>cyc_<resource-shape>` naming scheme, generated families such as `A57Write_#Lat#cyc_1L`, and combined-resource entries with explicit `NumMicroOps` / `ReleaseAtCycles`.
- Dependencies: A57 processor resources (`A57UnitB/I/M/L/S/X/W/V`) defined in `ARMScheduleA57.td`.
- Integration role: included by `ARMScheduleA57.td` so higher-level opcode mappings can be expressed as aliases and variants instead of duplicating raw resource declarations.
- Risks and study notes: dense combinatorial naming is easy to misuse, but it makes the higher-level schedule readable once the convention is learned; long-latency entries that pin `ReleaseAtCycles` model structural occupancy, not just result latency.
