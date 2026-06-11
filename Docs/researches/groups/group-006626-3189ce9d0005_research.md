## `sources/llvm-project/llvm/lib/Target/X86/X86IntrinsicsInfo.h`

- Purpose: central lookup table for X86 intrinsic lowering metadata. It classifies each `llvm.x86.*` intrinsic into a lowering pattern and associates one or two opcodes/ISD nodes used later by X86 SelectionDAG lowering.
- Important symbols: `IntrinsicType` is the pattern enum; `IntrinsicData` stores `{Id, Type, Opc0, Opc1}`; `X86_INTRINSIC_DATA` builds entries from `Intrinsic::x86_*`. `IntrinsicsWithChain` covers side-effecting / chain-sensitive intrinsics, while `IntrinsicsWithoutChain` covers ordinary value-producing intrinsics.
- Dependencies: `X86ISelLowering.h` provides `X86ISD::*` nodes, `X86InstrInfo.h` provides concrete opcodes like `X86::RDTSC`, and `llvm/IR/IntrinsicsX86.h` provides intrinsic IDs.
- Integration role: `getIntrinsicWithChain()` and `getIntrinsicWithoutChain()` do `lower_bound` lookups, so later lowering code can dispatch by table instead of large switch trees. `verifyIntrinsicTables()` is a debug-time integrity check for sorting and uniqueness.
- Risks: the tables are manually maintained and must stay sorted by intrinsic ID. A missing sort, duplicate, or wrong `IntrinsicType` silently misroutes lowering in release builds and only trips `assert`s in debug builds. `Opc0/Opc1` meaning is type-dependent, so entry mistakes are easy to make.
- Study notes: the file mixes several generations of ISA support in one registry: MMX/SSE/AVX/AVX512/AVX10/AMX-adjacent conversions, mask/round/SAE variants, and special cases like `INTR_TYPE_CAST_MMX`. The dominant pattern is “table-driven lowering policy,” not instruction semantics.

## `sources/llvm-project/llvm/lib/Target/X86/X86LoadValueInjectionLoadHardening.cpp`

- Purpose: machine pass implementing LVI load hardening. It models “gadgets” from load-like sources to leak/branch sinks, then inserts `LFENCE` so every CFG path from each source to each sink is cut by at least one fence.
- Important symbols: `MachineGadgetGraph` extends `ImmutableGraph<MachineInstr *, int>` and distinguishes CFG edges from gadget edges with `GadgetEdgeSentinel = -1`; `ArgNodeSentinel = nullptr` represents function arguments as gadget sources. Main logic lives in `X86LoadValueInjectionLoadHardeningImpl::{getGadgetGraph, trimMitigatedEdges, hardenLoadsWithHeuristic, hardenLoadsWithPlugin, insertFences}`.
- Configuration: hidden flags control plugin optimization (`x86-lvi-load-opt-plugin`), whether conditional branches count as sinks (`-no-cbranch`), and DOT emission/debug-only modes. If a plugin is supplied, the pass loads `optimize_cut` from a shared library and passes the graph as raw node/edge arrays.
- Dependencies: RDF (`DataFlowGraph`, `Liveness`) is used to walk def-use chains; `MachineLoopInfo`, `MachineDominatorTree`, and `MachineDominanceFrontier` support graph construction; `DynamicLibrary` is used for the external cut optimizer.
- Integration role: runs only when `X86Subtarget::useLVILoadHardening()` is enabled, and only on 64-bit targets. It supports both legacy and new PM, preserves CFG shape, and treats existing `LFENCE`s and, under control-flow-integrity mode, calls as mitigation barriers.
- Risks: the heuristic is intentionally approximate, not minimal. Sink detection is conservative but still local: `instrUsesRegToAccessMemory()` only inspects base/index address operands, and `instrUsesRegToBranch()` only checks direct register equality on conditional branches. The file also visibly contains a suspicious traversal check using `Def.Addr->getAttrs() & NodeAttrs::Dead` while iterating child defs, which is worth validating against intended dead-def filtering.
- Study notes: the pass repeatedly trims already-mitigated gadget edges before cutting more CFG edges. DOT output colors args blue, `LFENCE`s green, and gadget edges red/dashed, which makes the graph format useful for testing and audit.

## `sources/llvm-project/llvm/lib/Target/X86/X86LoadValueInjectionRetHardening.cpp`

- Purpose: machine pass for LVI return hardening. It replaces `RET64` with a fenced indirect jump sequence when a dead caller-saved scratch register is available.
- Important symbols: `runX86LoadValueInjectionRetHardening()` is the core routine. It uses `findDeadCallerSavedReg()` to choose a scratch GPR, then emits `POP64r`, `LFENCE`, and `JMP64r`; the inserted `POP64r` gets `MachineInstr::FrameDestroy`.
- Fallback behavior: if no scratch register is available, it emits `LFENCE` and `SHL64mi [RSP], 0` instead of deleting the return. That preserves the original `RET64` but forces a fenced stack memory access to validate the return slot/page.
- Dependencies: `X86InstrBuilder.h` for `addRegOffset`, `X86Subtarget` for feature gating, and standard machine IR building utilities.
- Integration role: enabled only when `useLVIControlFlowIntegrity()` is on and the subtarget is 64-bit. Both legacy and new PM entry points are present and preserve CFG analyses.
- Risks: the implementation only matches `X86::RET64` in visible code, so any other return-like opcodes would not be hardened here. The loop breaks after handling the first matching return in a block, which is likely fine for canonical MIR but is still a structural assumption.
- Study notes: the comment describes a pure replacement sequence, but the fallback path is slightly different: it inserts hardening before the existing return rather than replacing it with `jmp *reg`.

## `sources/llvm-project/llvm/lib/Target/X86/X86LowerAMXIntrinsics.cpp`

- Purpose: lowers selected AMX intrinsics into scalar IR loops so compilation can proceed without relying on AMX register allocation around shape-dependent intrinsics, especially at `-O0` / `optnone`.
- Important symbols: hidden option `enable-x86-scalar-amx`; class `X86LowerAMXIntrinsics`; helpers `createLoop()`, `createTileLoadStoreLoops<IsTileLoad>()`, `createTileDPLoops<IntrID>()`, `lowerTileLoadStore()`, `lowerTileDP()`, and `lowerTileZero()`.
- Lowered operations: tile load/store, tile zero, integer dot-product AMX intrinsics (`tdpbssd`, `tdpbsud`, `tdpbusd`, `tdpbuud`) and `tdpbf16ps`. The pass rewrites AMX values as `<256 x i32>` element updates via nested row/column/inner loops and recreates `x86_amx` with a `bitcast` at the end when needed.
- Dependencies: `DomTreeUpdater` and `LoopInfo` are updated as blocks are split and loops are synthesized; `IRBuilder`, `PatternMatch`, `SplitBlock`, and profiling metadata helpers are heavily used.
- Integration role: both PM styles are implemented. Visible gating is stricter than the file header suggests: the pass runs only when `enable-x86-scalar-amx` is set and the function is `optnone` or the codegen opt level is `None`.
- Risks: the implementation is intentionally specialized. It assumes AMX data is represented as `bitcast` of `<256 x i32>`, hard-codes 16-lane row indexing and dword-based shape conversions, and asserts that several operands are exactly `v256i32`. It is a correctness-oriented fallback, not a performance path.
- Study notes: `createLoop()` also maintains dominance/loop metadata and tries to attach plausible branch weights. The `tdpbf16ps` lowering path reconstructs BF16-packed operands by shuffling 16-bit halves into `float` pairs before doing `fmul`/reduction.

## `sources/llvm-project/llvm/lib/Target/X86/X86LowerAMXType.cpp`

- Purpose: lowers AMX type crossings and AMX-adjacent vector memory traffic. It turns `x86_amx`/vector casts plus ordinary load/store into `tileloadd64`/`tilestored64`, and falls back to explicit memory round-trips when direct combining is impossible.
- Important symbols: predicate helpers `isAMXCast`, `isAMXIntrinsic`, `containsAMXCode`; shape inference via `getShape()` and `getRowFromCol()`; three main transformers: `X86LowerAMXCast`, `X86LowerAMXType`, and `X86VolatileTileData`.
- `X86LowerAMXCast` handles cast simplification and rewrites patterns like load+`cast.vector.to.tile`, `cast.tile.to.vector`+store, `tilezero`, and some PHI webs with alternating A->B / B->A AMX casts. `X86LowerAMXType` handles remaining bitcasts by materializing allocas, stores, tile loads/stores, and reloads. `X86VolatileTileData` shortens AMX live ranges at backend `-O0` by forcing immediate tile stores and reload-before-use.
- Dependencies: `TargetLibraryInfo` is used for cleanup/DCE, `PatternMatch` and IR utilities drive recognition, and the pass relies on AMX intrinsics declared in `IntrinsicsX86.h`. It preserves CFG but not general scalar analyses.
- Integration role: `lowerAmxType()` orchestrates the whole pipeline: early exit if no AMX-producing instruction exists, then cast combining, full cast lowering, bitcast lowering, and optional volatility rewriting for fast register allocation scenarios.
- Risks: many policies are hard-coded, especially the 64-byte stride/stack layout and local shape-recovery logic. Several comments admit partial handling, such as PHI shape inference based on the first user chain only. When direct combination is not possible, the pass can introduce aggressive memory traffic and temporary allocas.
- Study notes: this file is the main bridge between generic IR vector form and AMX-only operations. The O0 volatility phase is a backend workaround: it is specifically trying to make AMX live ranges obvious to fast register allocation, not to improve generated code quality.

## `sources/llvm-project/llvm/lib/Target/X86/X86LowerTileCopy.cpp`

- Purpose: lowers machine-level tile-to-tile `COPY` because the ISA has no direct tile copy instruction. The replacement is tile store to a stack slot followed by tile load into the destination tile register.
- Important symbols: `lowerTileCopy()` is the core. It only runs when `X86MachineFunctionInfo::getAMXProgModel()` is `ManagedRA`, scans blocks backward with `LiveRegUnits`, allocates a tile spill slot, chooses a free `GR64` register for stride when possible, and emits `TILESTORED` + `TILELOADD` (or EVEX variants with EGPR support).
- Dependencies: `LiveRegUnits` provides local register availability, `MachineFrameInfo` creates spill objects, and `X86InstrBuilder` helpers wire frame references and address operands.
- Integration role: this is a late machine pass, intended by comment to run after copy propagation and before prolog/epilog insertion so it can still create frame objects. Both legacy and new PM wrappers are present.
- Risks: stride is hard-coded to `64`, every lowered tile copy allocates at least one new stack slot, and if no free GPR exists the pass spills/restores `RAX` through an extra stack slot. This is functional but can expand frame size and instruction count quickly in copy-heavy MIR.
- Study notes: only copies where both operands are in `X86::TILERegClass` are rewritten. Backward scanning plus `addLiveOuts()` makes the scratch-register choice block-local but liveness-aware enough for this expansion.
