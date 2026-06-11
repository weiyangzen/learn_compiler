## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64PBQPRegAlloc.cpp`

Purpose: implements AArch64-specific PBQP register-allocation constraints for Cortex-A57 FP/ASIMD multiply-accumulate patterns. The file biases allocator choices toward a balanced odd/even FP register mix by encoding parity preferences into PBQP edge costs, effectively mirroring the load-balancing policy described in the header comment.

Important symbols and behavior:
- `isOdd(unsigned reg)`: hardcoded parity classifier for `S`, `D`, and `Q` FP/NEON registers. Any unexpected register reaches `llvm_unreachable`, so callers must already have filtered to the expected classes.
- `haveSameParity(unsigned reg1, unsigned reg2)`: asserts both registers are FP/NEON via `AArch64InstrInfo::isFpOrNEON` and compares `isOdd`.
- `A57ChainingConstraint::addIntraChainConstraint(...)`: adds or refines a PBQP edge between accumulator-like values `Rd` and `Ra`. New edges assign `infinity` for overlapping physical-register interference and otherwise score `0.0` for same parity, `1.0` for opposite parity. Existing edges are strengthened so opposite-parity choices remain strictly more expensive than any same-parity choice.
- `A57ChainingConstraint::addInterChainConstraint(...)`: tracks active accumulator chains in `Chains`, migrates chain identity from `Ra` to `Rd`, then refines edges between overlapping live chains so same-parity assignments across distinct chains become more expensive than opposite-parity ones.
- `regJustKilledBefore(...)`: uses `LiveIntervals` and instruction `SlotIndex` to retire expired chain members.
- `A57ChainingConstraint::apply(...)`: scans each `MachineBasicBlock`, clears chain state per block, expires dead chains before each instruction, and only reacts to specific AArch64 fused multiply-add/sub opcodes plus `FMLAv2f32` / `FMLSv2f32`.

Dependencies:
- PBQP graph APIs from `llvm/CodeGen/RegAllocPBQP.h` and `PBQPRAConstraint`.
- liveness/interference queries from `LiveIntervals`.
- target-specific register facts from `AArch64InstrInfo`, `AArch64RegisterInfo`, and `TargetRegisterInfo::regsOverlap`.
- machine IR traversal via `MachineFunction`, `MachineBasicBlock`, and `MachineInstr`.

Integration role: this is the concrete backend policy implementation behind the AArch64 PBQP constraint hook declared in the companion header. It does not allocate registers itself; it mutates PBQP costs so the generic PBQP allocator prefers parity patterns believed to schedule better on Cortex-A57.

Risks:
- Parity knowledge is fully enumerated and duplicated by register name; adding/removing relevant FP register classes would require manual updates.
- `llvm_unreachable` and FP/NEON assertions make this brittle if the constraint is ever applied to unexpected registers.
- `Chains.clear()` at basic-block boundaries intentionally limits scope; the inline `FIXME` shows uncertainty about whether MF-wide tracking would be more correct.
- In the chain-expiration loop, `toDel` is recreated inside the `for (auto r : Chains)` iteration, which works but is awkward and worth scrutiny if the logic changes.
- Cost refinement assumes the PBQP edge already exists in inter-chain handling and asserts otherwise.

Study notes:
- Read this as a cost-shaping pass over PBQP edges, not as a standalone optimizer.
- The key policy is asymmetric by context: inside one chain it prefers same parity; across simultaneously live chains it prefers opposite parity.
- The opcode switch is the practical definition of which instruction forms participate in this model.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64PBQPRegAlloc.h`

Purpose: declares the AArch64/Cortex-A57 PBQP register-allocation constraint object used to inject backend-specific costs into the generic PBQP allocator.

Important symbols/configuration:
- `class A57ChainingConstraint : public PBQPRAConstraint`: the backend constraint implementation.
- `void apply(PBQPRAGraph &G) override;`: main entry point invoked by the PBQP framework.
- `SmallSetVector<unsigned, 32> Chains;`: preserves active chain registers with deterministic iteration and uniqueness.
- `const TargetRegisterInfo *TRI;`: cached register-info pointer used by the implementation.
- Private helpers:
  - `addIntraChainConstraint(...)`
  - `addInterChainConstraint(...)`

Dependencies:
- `llvm/ADT/SetVector.h` for `SmallSetVector`.
- `llvm/CodeGen/PBQPRAConstraint.h` for the base class and graph types.
- Forward declaration of `TargetRegisterInfo` keeps the header light.

Integration role: this header is the interface boundary between AArch64 backend code and the generic PBQP register allocator infrastructure. It exposes only the constraint class; all policy details remain in the `.cpp`.

Risks:
- The header documents “A57 specific constraints” but does not expose any configuration knobs, so behavior is fixed at compile time.
- `TRI` is non-owning and initialized later in `apply`, so correct call sequencing is assumed by design.

Study notes:
- The public surface is intentionally minimal: one override plus private state/helpers.
- The comments define the conceptual split clearly: “intra-chain” means `parity(Rd) == parity(Ra)` preference; “inter-chain” means constraints between separate existing chains.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64PassRegistry.def`

Purpose: X-macro registry of AArch64 backend passes. This file is meant to be included multiple times with different macro definitions so pass names and constructors can be harvested without duplicating the pass list.

Important symbols/configuration:
- No include guard by design; comment explicitly says so.
- Defines empty fallback macros for `MODULE_PASS`, `FUNCTION_PASS`, and `MACHINE_FUNCTION_PASS`, then invokes them for each registered pass and undefines them after use.
- Visible registry entries include:
  - module pass: `"aarch64-lower-homogeneous-prolog-epilog"`
  - machine-function passes such as `"aarch64-a57-fp-load-balancing"`, `"aarch64-branch-targets"`, `"aarch64-ccmp"`, `"aarch64-copyelim"`, `"aarch64-expand-pseudo"`, `"aarch64-ptrauth"`, `"aarch64-sls-hardening"`, and others.
- There are no `FUNCTION_PASS` entries in this snippet; the macro is still defined/undefined to keep inclusion patterns uniform.

Dependencies:
- Depends on includers providing compatible macro definitions and having the referenced pass factory symbols visible.
- Registry strings are the pass-pipeline names; constructor expressions such as `AArch64A57FPLoadBalancingPass()` are the creation hooks.

Integration role: this file is central pass-registration metadata for the AArch64 backend. It binds textual pipeline names to pass-construction expressions and allows different registries or pass builders to consume one canonical list.

Risks:
- String names are effectively API surface for pass pipelines; renaming them can break downstream pass pipeline specifications.
- The X-macro pattern is concise but easy to misuse if an includer forgets to define macros consistently.
- Registry order can matter for generated tables or user-facing listings depending on the includer.

Study notes:
- Treat this as declarative metadata, not executable pass logic.
- The presence of `"aarch64-a57-fp-load-balancing"` is relevant context for the PBQP constraint file’s comments, but this file only registers passes; it does not show scheduling or invocation order.
