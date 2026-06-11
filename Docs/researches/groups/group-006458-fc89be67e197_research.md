## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIInstructions.td`

Purpose: central TableGen description file for AMDGPU SI/GCN instruction selection glue. In this excerpt it does three jobs: pulls in core opcode families (`SOPInstructions.td`, `VOPInstructions.td`, `SMInstructions.td`, `FLATInstructions.td`, `BUFInstructions.td`, `EXPInstructions.td`, `DSDIRInstructions.td`, `VINTERPInstructions.td`), defines many SI-specific pseudos and generic opcodes, and encodes a very large body of SelectionDAG/GlobalISel patterns that map LLVM IR/intrinsics/legalized DAG shapes onto AMDGPU machine instructions.

Important symbols/configuration:
- `GCNPat`, `UniformSextInreg`, `DivergentSextInreg`: reusable pattern wrappers that steer matching based on divergence.
- VINTRP block: `V_INTERP_P1_F32`, `V_INTERP_P2_F32`, `V_INTERP_MOV_F32` with subtarget gates like `has32BankLDS`, `has16BankLDS`, `isNotGFX90APlus`.
- Pseudos for late/custom lowering: traps (`ENDPGM_TRAP`, `SIMULATED_TRAP`), fences (`ATOMIC_FENCE`), whole-wave/WQM control (`WQM`, `SOFT_WQM`, `STRICT_WWM`, `ENTER_STRICT_WWM`, `SI_INIT_WHOLE_WAVE`, `SI_WHOLE_WAVE_FUNC_RETURN`), chain/tail calls (`SI_TCRETURN*`, `SI_CS_CHAIN_TC_*`), CFG structurizer ops (`SI_IF`, `SI_ELSE`, `SI_LOOP`, `SI_END_CF`), spill/restore families, indirect register access pseudos, and `SI_EARLY_TERMINATE_SCC0`.
- Pattern-control predicates are pervasive: `WaveSizePredicate`, `True16Predicate`, `SubtargetPredicate`, `OtherPredicates`, `GISelShouldIgnore`, `AddedComplexity`. These are the main configuration knobs deciding instruction forms across wave32/wave64, true16/fake16/no-true16, and gfx generation boundaries.
- Generic GlobalISel opcodes near the end (`G_AMDGPU_*`, `G_SI_CALL`) model AMDGPU-specific generic operations before final selection.

Dependencies:
- Depends heavily on register classes/types/macros defined elsewhere: `VGPR_32`, `SReg_64`, `VReg_64`, `VOP3Mods`, `DivergentBinFrag`, `UniformBinFrag`, `Extract_Element`, `BitConvert`, etc.
- Relies on many AMDGPU intrinsics and pseudo SDNodes visible in patterns: `int_amdgcn_*`, `AMDGPU*`, `fptrunc_round`, `readcyclecounter`, `callseq_start/end`, `sponentry`, `fcanonicalize`, `bswap`, `fcopysign`, `fshr`, `ptradd`.
- Integration with later passes is explicit via `usesCustomInserter`, `isMeta`, `isAsmParserOnly`, and comments naming consumers like WQM pass, ModeRegister pass, CFG structurizer, SIFoldOperands, regalloc/spill lowering.

Integration role:
- This file is the declarative contract between LLVM IR/legalized DAG/GlobalISel generic ops and concrete AMDGPU ISA or pseudo-ISA.
- Many definitions intentionally defer lowering to later C++ passes: custom inserters expand complex pseudos, branch/control-flow pseudos survive until CFG/late branch lowering, spill pseudos survive until frame lowering, and generic `G_AMDGPU_*` ops preserve AMDGPU semantics through GISel.
- The file also encodes codegen policy, not just legality: e.g. preferring `mac` over `mad`, choosing SALU vs VALU by divergence, selecting true16/fake16 forms, and using `AddedComplexity` to bias pattern choice.

Risks:
- Pattern precedence is fragile: many comments reference workaround behavior (`AddedComplexity`, `GISelShouldIgnore`, duplicate patterns, phase-ordering workarounds, “FIXME” notes). Small edits can silently change selected encodings.
- Subtarget/predicate combinatorics are high. Features like wave size, gfx generation, denorm modes, true16 mode, and packed-instruction support interact throughout; regressions can be architecture-specific.
- Numerous pseudos require exact late expansion semantics (`usesCustomInserter`, terminator wrappers, whole-wave returns, chain calls). Misalignment with lowering passes can produce invalid CFG, wrong EXEC handling, or bad liveness.
- Spill/indirect-addressing pseudos touch `M0`, `EXEC`, `SCC`, `VCC`, AGPR/VGPR differences, and size accounting; those are sensitive to register allocation and ABI details.

Study notes:
- Read this file by subsystem, not linearly: VINTRP, pseudo/control-flow, spill/indirect addressing, type-conversion/canonicalization patterns, then GenericISel opcodes.
- Track how divergence splits scalar vs vector lowering: `Uniform*` patterns usually target SALU/SGPR forms, `Divergent*` patterns target VALU/VGPR forms.
- The most important late-lowering hooks in this excerpt are `SI_EARLY_TERMINATE_SCC0`, `SI_RETURN_TO_EPILOG`, `SI_CS_CHAIN_TC_*`, whole-wave pseudos, and spill/indirect-access pseudos; these are where TableGen intent crosses into C++ implementation.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SILateBranchLowering.cpp`

Purpose: late machine pass that performs final branch-oriented cleanup/lowering, specifically early-terminate lowering, chain-call pseudo expansion, and placement normalization for `SI_RETURN_TO_EPILOG`.

Important symbols/configuration:
- `SILateBranchLowering` holds `GCNSubtarget`, `SIInstrInfo`, `SIRegisterInfo`, `MachineDominatorTree`, `MachineLoopInfo`, and `AMDGPU::LaneMaskConstants`.
- Main helpers:
  - `generateEndPgm`: emits required PS null export if needed, then `S_ENDPGM`.
  - `splitBlock`: splits a `MachineBasicBlock` at an inserted branch and updates dominator tree and optional loop info.
  - `copyOpWithoutRegFlags`: copies operands while stripping register flags like kill/dead.
  - `expandChainCall`: lowers `SI_CS_CHAIN_TC_*` pseudos into EXEC setup plus final `SI_TCRETURN_CHAIN`; dynamic-VGPR form also emits `S_ALLOC_VGPR` and `S_CSELECT_B64`/lane-mask select.
  - `earlyTerm`: converts `SI_EARLY_TERMINATE_SCC0` into `S_CBRANCH_SCC0` to a shared early-exit block.
- Pass plumbing exists in both legacy and new PM forms; preserved analyses are `MachineDominatorTree` and `MachineLoopInfo`.

Dependencies:
- Includes AMDGPU target headers plus machine CFG analyses: `MachineDominators`, `MachineLoopInfo`, `SIMachineFunctionInfo`.
- Uses AMDGPU target metadata queries from the function/subtarget: calling convention, color/depth export requirements, gfx generation, null-export target capability.
- Depends on pseudos and named operands defined elsewhere in the AMDGPU backend, especially the `SI_CS_CHAIN_TC_*`, `SI_EARLY_TERMINATE_SCC0`, and `SI_RETURN_TO_EPILOG` opcodes.

Integration role:
- This is the concrete late-lowering implementation for pseudos introduced earlier in instruction selection/TableGen.
- It finalizes branch structure close to emission time: removes useless fallthrough `S_BRANCH` at `-O0`, materializes a shared early-exit epilog block, normalizes return-to-epilog placement, and converts chain-call pseudos into hardware-visible control-flow instructions.
- The pass is careful to keep machine CFG analyses valid by explicitly mutating dominator and loop info during splits and edge insertions.

Risks:
- CFG correctness depends on the manual analysis maintenance in `splitBlock`, `earlyTerm`, and epilog rewrites. Missing an update would corrupt later passes.
- `expandChainCall` intentionally strips reg flags when operands are reused across multiple new instructions; incorrect handling here would create bad kill semantics and post-RA hazards.
- `generateEndPgm` encodes shader-stage and export assumptions. Pixel-shader exit behavior changes with gfx generation and export flags; mistakes would break shader termination semantics.
- Early termination is explicitly skipped for GS. That special case is easy to overlook when modifying the pass.

Study notes:
- Pair this file with the pseudos in `SIInstructions.td`: `SI_EARLY_TERMINATE_SCC0`, `SI_RETURN_TO_EPILOG`, `SI_CS_CHAIN_TC_W32/W64(_DVGPR)`, and `SI_TCRETURN_CHAIN`.
- The control-flow transformations are modest but very targeted: one shared early-exit block, one shared empty end block for epilog returns, and in-place pseudo expansion for chain calls.
- `LaneMaskConstants` is the key abstraction for wave32/wave64-sensitive EXEC manipulation; it supplies the right EXEC register, move opcode, and cselect opcode without hardcoding width-specific forms.
