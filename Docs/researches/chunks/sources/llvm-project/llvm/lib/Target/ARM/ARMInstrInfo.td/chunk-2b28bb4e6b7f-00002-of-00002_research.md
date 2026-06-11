## `sources/llvm-project/llvm/lib/Target/ARM/ARMInstrInfo.td`

This chunk defines ARM target pseudo-instructions in LLVM TableGen, primarily for Windows SEH/unwind and C++ exception handling control flow.

**Purpose**
These are `PseudoInst` definitions, meaning they are compiler-internal instructions used during code generation rather than direct ARM machine opcodes. The visible SEH pseudos model unwind/prolog/epilog annotations, while `CLEANUPRET` and `CATCHRET` model exception-handling terminators.

**Important Symbols**
- `SEH_SaveFRegs`: pseudo with immediate operands `$first`, `$last`; likely records a saved floating-register range.
- `SEH_SaveLR`: pseudo with immediate `$offst`; marked `isTerminator = 1`.
- `SEH_Nop`: pseudo with immediate `$wide`.
- `SEH_Nop_Ret`: pseudo with immediate `$wide`; marked `isTerminator = 1`.
- `SEH_PrologEnd`: pseudo marking end of prolog.
- `SEH_EpilogStart`: pseudo marking start of epilog.
- `SEH_EpilogEnd`: pseudo marked `isTerminator = 1`.
- `CLEANUPRET`: pseudo return/barrier terminator matched from DAG pattern `[(cleanupret bb)]`.
- `CATCHRET`: pseudo return/barrier terminator with destination/source branch targets, matched from `[(catchret bb:$dst, bb:$src)]`.

**Configuration / Flags**
The exception pseudos are defined under:

```tablegen
let isTerminator = 1, isReturn = 1, isBarrier = 1,
    isCodeGenOnly = 1, hasNoSchedulingInfo = 1 in { ... }
```

This makes them terminal control-flow instructions, return-like, non-fallthrough barriers, unavailable to assembly as real ISA instructions, and exempt from scheduling model requirements.

Several SEH pseudos are individually marked `isTerminator = 1`, indicating they affect machine basic block termination even though they are not real hardware instructions.

**Dependencies**
Visible dependencies are TableGen classes/types and pattern operands:
- `PseudoInst`
- `Sched<[]>`
- `NoItinerary`
- `i32imm`
- `arm_br_target`
- SelectionDAG pattern nodes: `cleanupret`, `catchret`, `bb`

These symbols must be defined elsewhere in LLVM TableGen infrastructure or ARM target descriptions.

**Integration Role**
This file contributes ARM instruction definitions consumed by LLVM TableGen to generate instruction enums, descriptors, pattern matchers, and codegen metadata. The pseudos here let later ARM backend passes represent SEH unwind boundaries and exception-control transfers in the machine instruction stream before final emission/lowering.

**Risks**
- Incorrect `isTerminator`, `isReturn`, or `isBarrier` flags can corrupt CFG reasoning, block layout, liveness, or fallthrough handling.
- Operand type mismatches for `CATCHRET` branch targets could break instruction selection or verifier expectations.
- SEH pseudos with terminator behavior need careful placement; if emitted or lowered incorrectly, unwind metadata or epilog/prolog recognition may be wrong.

**Study Notes**
This chunk is TableGen, not executable C++. The key thing to study is how pseudo-instruction metadata drives backend behavior: scheduling is disabled, real encoding is absent, and semantic flags communicate control-flow meaning to machine-level LLVM passes.
