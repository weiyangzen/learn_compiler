## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCISelDAGToDAG.cpp`

This chunk implements late SelectionDAG preprocessing and peephole optimization for the LLVM PowerPC backend. It operates after DAG legalization / selection has exposed PowerPC machine opcodes, replacing DAG nodes with cheaper equivalent forms before scheduling.

Purpose:
- Simplifies boolean extension patterns, condition-register logic, PPC64 zero-extension idioms, VSX lane swaps, TLS/local-access address arithmetic, and memory-address folding.
- Creates the final PowerPC DAG pass via `llvm::createPPCISelDag`.

Important symbols and behavior:
- `PPCDAGToDAGISel::foldBoolExts`
  - Applies only when `Subtarget->useCRBits()` is true.
  - Folds arithmetic users of `zext/sext/anyext i1` into a `select` when both true/false folded constants are materializable as signed 16-bit immediates.
  - Avoids folding when results are `undef`.

- `PPCDAGToDAGISel::PreprocessISelDAG`
  - Walks all DAG nodes backward.
  - Currently invokes `combineToCMPB` for `ISD::OR`, then `foldBoolExts`.
  - Replaces uses and removes dead nodes if changes were made.

- `PPCDAGToDAGISel::PostprocessISelDAG`
  - Skips all peepholes at `-O0`.
  - Runs `PeepholePPC64`, `PeepholeCROps`, and `PeepholePPC64ZExt`.

- `AllUsersSelectZero` / `SwapAllSelectUsers`
  - Detects CR-producing nodes used only by integer selects where the false operand is literal zero.
  - Enables condition inversion plus select operand swapping to avoid materializing zero.

- `PPCDAGToDAGISel::PeepholeCROps`
  - Iteratively simplifies PowerPC condition-register machine opcodes:
    - `CRAND`, `CRNAND`, `CROR`, `CRXOR`, `CRNOR`, `CREQV`, `CRANDC`, `CRORC`
    - select opcodes such as `SELECT_I4`, `SELECT_I8`, `SELECT_F4`, vector selects, SPE selects
    - branches `BC` / `BCn`
  - Handles constants `CRSET` / `CRUNSET`, negations via `CRNOR x,x` or `CRNOT`, identity laws, De Morgan transformations, and select swapping.
  - Repeats until no further modification, removing dead nodes each iteration.

- `PeepholePPC64ZExtGather`
  - Recursively determines whether a 32-bit machine-op subgraph is known to produce zero in the high 32 bits.
  - Recognizes frontier ops such as `RLWINM`, `RLWNM`, `SLW`, `SRW`, `LI`, `LIS`, `LHBRX`, `LWBRX`, `CNTLZW`, `CNTTZW`.
  - Looks through selected ops including `RLWIMI`, `OR`, `SELECT_I4`, `ORI`, `ORIS`, `AND`, `ANDI_rec`, `ANDIS_rec`.

- `PPCDAGToDAGISel::PeepholePPC64ZExt`
  - PPC64-only.
  - Removes canonical `i32 -> i64` zero-extension pattern:
    - `RLDICL (INSERT_SUBREG (IMPLICIT_DEF), op32, sub_32), 0, 32`
  - Promotes qualifying 32-bit machine opcodes to 64-bit variants such as `RLWINM8`, `SLW8`, `LI8`, `OR8`, `SELECT_I8`, `AND8`.
  - Aborts if promoted nodes have uses outside the promoted subgraph, except the original `INSERT_SUBREG`.

- `isVSXSwap`, `isLaneInsensitive`, `reduceVSXSwap`
  - Detects VSX lane swaps expressed as `XXPERMDIs`, `XXPERMDI`, or `XXSLDWI` with immediate `2`.
  - Removes redundant swap pairs around lane-insensitive vector operations.
  - Lane-insensitive op list includes vector add/sub, avg, min/max, bitwise ops, and `VMULUWM`.

- `hasAIXSmallTLSAttr`, `isEligibleToFoldADDIForFasterLocalAccesses`, `foldADDIForFasterLocalAccesses`
  - Implements AIX small TLS / non-TOC local-exec or local-dynamic address folding.
  - Requires `ADDI8`, appropriate subtarget TLS support or `aix-small-tls` global attribute, compatible TLS model / target flags, and thread-pointer constraints for local-exec.
  - Folds:
    - `addi rN, r13, sym@[le|ld]`
    - `addi rM, rN, imm`
    - into one `addi` with symbol offset adjusted.

- `PPCDAGToDAGISel::PeepholePPC64`
  - Walks machine DAG nodes backward.
  - Runs VSX swap reduction and TLS ADDI folding.
  - Folds add-immediate address computations into loads/stores when relocation flags, alignment, displacement, and opcode constraints permit.
  - Handles load/store families including integer, floating, and decimal floating load/store opcodes.
  - Carefully preserves relocation information using target flags such as `MO_DTPREL_LO`, `MO_TLSLD_LO`, and `MO_TOC_LO`.

Dependencies and integration:
- Heavily depends on LLVM SelectionDAG APIs: `SDNode`, `SDValue`, `SelectionDAG`, `MachineSDNode`, `SDLoc`, `EVT`, `MVT`.
- Uses PowerPC backend opcode namespaces: `PPC::...`, `PPCISD::...`, `PPCII::...`.
- Relies on target/subtarget state through `Subtarget`, `TM`, `PPCSubtarget`, ABI checks, TLS model, and pointer alignment from `DataLayout`.
- Mutates DAG nodes in place via `ReplaceUses`, `ReplaceAllUsesOfValueWith`, `UpdateNodeOperands`, `SelectNodeTo`, `RemoveDeadNode`, and `RemoveDeadNodes`.
- Final entry point visible here is `createPPCISelDag`, which returns `PPCDAGToDAGISelLegacy`.

Risks:
- These peepholes are correctness-sensitive because they rewrite machine-level DAG nodes after instruction selection.
- CR transformations depend on exact boolean identities and operand ordering; degenerate selects are explicitly avoided to prevent infinite loops.
- PPC64 zero-extension promotion temporarily creates inconsistent operand/result types during mutation, relying on the full promotion set to restore consistency.
- Address folding must preserve relocation flags and symbol addends exactly, especially for TOC, TLS, AIX ABI, and alignment-sensitive memory operations.
- `reduceVSXSwap` assumes later dead-code elimination can remove remaining swap chain uses.

Study notes:
- Read this chunk as late backend DAG cleanup, not generic IR optimization.
- The main recurring pattern is: prove a narrow machine-specific invariant, rewrite to a cheaper PowerPC opcode sequence, then remove dead DAG nodes.
- Pay special attention to one-use checks, outside-use checks, ABI gates, and alignment checks; these are the safeguards that make otherwise aggressive rewrites valid.
