## `sources/llvm-project/llvm/lib/Target/ARM/ARMConstantIslandPass.cpp`
Purpose: post-register-allocation `MachineFunctionPass` that fixes ARM/Thumb PC-relative reachability by scattering constant-pool entries and inline jump tables through a function, then iteratively lengthening/shrinking branches and optimizing Thumb2 table branches.

Important symbols/configuration:
- `ARMConstantIslands` owns the pass state: `WaterList`, `CPUsers`, `CPEntries`, `ImmBranches`, `T2JumpTables`, plus subtarget/context pointers (`TII`, `STI`, `AFI`, `DT`, `BBUtils`).
- `CPUser` models one instruction using a constant/jump-table entry, including displacement limits, negative-offset allowance, and `HighWaterMark` to force monotonic movement and convergence.
- `CPEntry` models one materialized pool/jump-table entry plus refcount.
- Hidden CLI knobs materially affect behavior: `arm-adjust-jump-tables`, `arm-constant-island-max-iteration`, `arm-synthesize-thumb-1-tbb`.
- Pass statistics (`NumCPEs`, `NumSplit`, `NumCBrFixed`, `NumTBs`, etc.) expose how much rewriting occurred.

Dependencies:
- Uses ARM target utilities (`ARMBasicBlockUtils`, `ARMFunctionInfo`, `ARMSubtarget`, `ARMBaseInstrInfo`) and machine CFG/layout analyses (`MachineDominatorTree`, `LivePhysRegs`, `MachineConstantPool`, `MachineJumpTableInfo`).
- Relies on precise block size/offset tracking via `BBUtils`; most transformations immediately recompute sizes and offsets.
- TBB/TBH handling depends on inline jump tables and Thumb mode, and is disabled under some hardening modes (`hardenSlsRetBr`, execute-only).

Integration role:
- `runOnMachineFunction` is the orchestration point: renumber blocks, optionally reorder jump-table targets, align non-fallthrough blocks, initially place constants/jump tables, scan function metadata, remove dead entries, then iterate constant-pool relocation and branch fixups until convergence.
- Late optimizations shrink Thumb2 literal loads/branches and turn eligible jump tables into `TBB/TBH`.
- At the end it records cloned constant-pool mappings into `ARMFunctionInfo`, so later stages can relate original and cloned entries.

Risks:
- Convergence is heuristic; the pass hard-fails if constant-pool or branch fixup iterations exceed limits.
- Correctness is layout-sensitive: every split/move/removal must keep CFG, liveness, block numbering, alignment, and offsets synchronized.
- Thumb/ARM differences are everywhere: PC bias, alignment rounding, branch encodings, jump-table alignment, Windows relocation constraints, IT-block splitting hazards.
- Jump-table optimization is conservative; mis-preserving base/index registers or reordering blocks incorrectly would break table dispatch.

Study notes:
- Good entry points are `initializeFunctionInfo`, `handleConstantPoolUser`, `createNewWater`, `fixupConditionalBr`, and `optimizeThumb2JumpTables`.
- The core invariant is “entries start at end of function and only move monotonically earlier,” except reuse of existing in-range clones.
- `WaterList` means “safe insertion points after non-fallthrough blocks”; much of the algorithm is choosing or creating water with minimum padding growth.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMConstantPoolValue.cpp`
Purpose: implements ARM-specific `MachineConstantPoolValue` subclasses used to represent relocatable constant-pool payloads such as globals, external symbols, and machine basic blocks.

Important symbols/configuration:
- `ARMConstantPoolValue` stores ARM-specific relocation metadata: `LabelId`, `Kind`, `PCAdjust`, `Modifier`, `AddCurrentAddress`.
- `getModifierText()` defines textual spellings for supported modifiers like `TLSGD`, `GOT_PREL`, `TPOFF`, `SECREL`, `SBREL`.
- `hasSameValue()` in the base class only treats `CPValue` and `CPExtSymbol` as shareable when the ARM metadata matches.
- Derived classes:
  - `ARMConstantPoolConstant` wraps `Constant*`/`GlobalValue*`/promoted globals.
  - `ARMConstantPoolSymbol` wraps external symbol names.
  - `ARMConstantPoolMBB` wraps `MachineBasicBlock*`.

Dependencies:
- Built on LLVM IR entities (`Constant`, `GlobalValue`, `GlobalVariable`, `BlockAddress`) and codegen constant-pool infrastructure.
- Uses `FoldingSetNodeID` for DAG CSE identity and `dyn_cast`/`cast` for subtype matching.

Integration role:
- Factory `Create(...)` helpers are used by target lowering/pseudo expansion to request ARM-flavored constant-pool entries.
- `getExistingMachineCPValue` implementations deduplicate entries inside `MachineConstantPool`; `ARMConstantPoolConstant` additionally merges `GVars` from promoted globals when sharing an entry.
- `print()` methods encode relocation/PC-adjust semantics for MIR/debug output.

Risks:
- Sharing rules are subtle; base and derived equality must stay aligned with relocation semantics or distinct entries may be merged incorrectly.
- `print()` and modifier spelling matter for diagnostics and possibly MIR readability.
- `ARMConstantPoolConstant::print()` uses `CVal->getName()`, so anonymous constants would not carry much context in dumps.

Study notes:
- Focus on the distinction between structural identity in `equals(...)` and broader semantic compatibility in `hasSameValue(...)`.
- `AddCurrentAddress` and `PCAdjust` are the key ARM-specific fields that explain why plain LLVM constants are not enough.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMConstantPoolValue.h`
Purpose: declares the ARM constant-pool value hierarchy and the ARM-specific relocation/classification enums used by ARM backend codegen.

Important symbols/configuration:
- `namespace ARMCP` defines:
  - `ARMCPKind`: `CPValue`, `CPExtSymbol`, `CPBlockAddress`, `CPLSDA`, `CPMachineBasicBlock`, `CPPromotedGlobal`.
  - `ARMCPModifier`: `no_modifier`, `TLSGD`, `GOT_PREL`, `GOTTPOFF`, `TPOFF`, `SECREL`, `SBREL`.
- `ARMConstantPoolValue` extends `MachineConstantPoolValue` with ARM relocation metadata and provides:
  - type predicates like `isGlobalValue()`, `isExtSymbol()`, `isPromotedGlobal()`
  - `getExistingMachineCPValueImpl<Derived>()` template for dedup scanning
  - `equals`, `hasSameValue`, `addSelectionDAGCSEId`, `print`, `dump`.
- `ARMConstantPoolConstant` tracks `const Constant *CVal` plus a `SmallPtrSet` of promoted globals.
- `ARMConstantPoolSymbol` stores symbol text as `std::string`.
- `ARMConstantPoolMBB` stores a `MachineBasicBlock*`.

Dependencies:
- Depends on LLVM codegen constant-pool APIs, `SmallPtrSet`, `iterator_range`, RTTI helpers, and forward declarations for IR/MIR node types.
- The template dedup helper assumes constant-pool entries are ARM subclasses and alignment-compatible.

Integration role:
- This header is the ABI contract between ARM lowering/pseudo-expansion code that creates ARM constant-pool references and the later constant-island / assembly-printing machinery that consumes them.
- `classof` methods enable LLVM-style RTTI across ARM constant-pool subclasses.

Risks:
- Equality and dedup are alignment-sensitive: `getExistingMachineCPValueImpl` only matches entries with `getAlign() >= Alignment`.
- `equals(...)` only compares `LabelId`, `PCAdjust`, and `Modifier` in the base; subtype data must be checked in derived overrides.
- The type predicates are tied directly to `Kind`; any future kind additions require updating `classof` logic and sharing rules.

Study notes:
- Read this header together with `ARMConstantPoolValue.cpp`; most behavior is simple declarations here, but the important design is the split between generic ARM metadata and subtype-specific payload.
- `CPPromotedGlobal` is the unusual case: one constant payload can track multiple promoted globals via `GVars`.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMExpandPseudoInsts.cpp`
Purpose: post-RA `MachineFunctionPass` that expands ARM/Thumb pseudo-instructions into concrete machine instructions so later scheduling, layout, and emission operate on real encodings.

Important symbols/configuration:
- `ARMExpandPseudo` owns target context (`TII`, `TRI`, `STI`, `AFI`) and expands one instruction at a time via `ExpandMI`.
- `VerifyARMPseudo` optionally runs `MF.verify()` after expansion.
- `NEONLdStTableEntry` plus the giant sorted `NEONLdStTable` drive table-based lowering of many NEON load/store pseudos; fields capture real opcode, load/store, writeback form, register spacing, element count, and operand-copy quirks.
- Helper routines cover major pseudo families:
  - `ExpandVLD`, `ExpandVST`, `ExpandLaneOp`, `ExpandVTBL`, `ExpandMQQPRLoadStore`
  - 32-bit immediate materialization: `ExpandTMOV32BitImm`, `ExpandMOV32BitImm`
  - CMSE hardening/save-restore sequences: `CMSEClear*`, `CMSESaveClearFPRegs*`, `CMSERestoreFPRegs*`
  - atomic compare-swap loop lowering: `ExpandCMP_SWAP`, `ExpandCMP_SWAP_64`

Dependencies:
- Pulls in ARM subtarget/instr/register info, ARM constant-pool value creation, machine frame/jump-table/live-reg helpers, and MC asm info.
- Several transformations are subtarget- and ABI-sensitive: Thumb1 vs Thumb2, ARMv6T2+, Windows relocation rules, V8-M/V8.1-M security features, hard-float availability, endianness.

Integration role:
- This pass is late codegen glue: it turns MIR pseudos from earlier lowering/isel phases into actual instruction sequences while preserving memrefs, implicit operands, call info, bundle requirements, and live-ins.
- It interfaces directly with constant-pool machinery when expanding thread-pointer and global-address pseudos using `ARMConstantPoolConstant`/`ARMConstantPoolSymbol`.
- Some expansions deliberately create CFG structure, not just instruction substitution, notably compare-swap loops and CMSE secure-call/return sequences.

Risks:
- Table-driven NEON lowering is brittle: pseudo opcode ordering must stay sorted and operand conventions must match the table metadata exactly.
- Many expansions preserve subtle metadata: kill/dead/undef flags, implicit operands, memoperands, additional call info, Windows bundling constraints. Missing any of these can create backend miscompiles.
- Security-related CMSE code contains mitigation logic for specific CVEs; reordering or “simplifying” these sequences is risky.
- Immediate materialization paths differ sharply by ISA level and symbol-vs-immediate operand kind; Windows address operands cannot be split freely.

Study notes:
- The visible file is best studied in slices: NEON table-driven expansion, immediate/global materialization, CMSE security pseudos, and atomic cmp-swap lowering are largely separate subsystems.
- `ExpandMI` is the dispatch hub; when tracing a pseudo, find its case there, then follow the helper.
- The constant-pool interaction here is a useful bridge to `ARMConstantPoolValue.*`: pseudos like `TPsoft`, `LDRLIT_*`, and `MOV_ga_pcrel*` create ARM-specific constant-pool entries that the constant-island pass later relocates.
