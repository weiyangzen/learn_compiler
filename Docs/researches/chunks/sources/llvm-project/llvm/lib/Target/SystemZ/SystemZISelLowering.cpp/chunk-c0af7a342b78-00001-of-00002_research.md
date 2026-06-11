## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZISelLowering.cpp`

Partial view of LLVM’s SystemZ SelectionDAG lowering implementation. This chunk defines much of `SystemZTargetLowering` setup and many custom lowerings for SystemZ/z/Architecture code generation.

Purpose:
- Configures legal/custom/expanded DAG operations for SystemZ based on subtarget facilities: high-word, vector, vector enhancements 1/2/3, miscellaneous extensions, soft-float, z/OS XPLINK64, ELF.
- Lowers calling conventions, argument/result passing, varargs, tail calls, TLS/global addresses, inline asm constraints, comparisons, vector constants/shuffles, atomics, dynamic stack allocation, setjmp/longjmp, and many integer/vector arithmetic operations.
- Bridges LLVM generic ISD nodes and SystemZ-specific `SystemZISD::*` nodes used later by instruction selection.

Important symbols and configuration:
- `EnableIntArgExtCheck`: command-line flag for ABI checking of narrow integer argument extension, default disabled.
- `Comparison`: local struct carrying compare operands, strict-FP chain, compare opcode, integer compare flavor, valid CC mask, and true CC mask.
- `SystemZTargetLowering::SystemZTargetLowering`: central target-lowering constructor. Registers legal types/classes and operation actions for scalar integer, FP, vector, atomics, address lowering, varargs, intrinsics, strict FP, and DAG combines.
- `SystemZVectorConstantInfo`: analyzes 128-bit vector constants and chooses vector-generation forms such as byte masks, replicate immediate, or rotate-mask generation.
- Calling convention helpers:
  - `convertLocVTToValVT`
  - `convertValVTToLocVT`
  - `lowerI128ToGR128`
  - `lowerGR128ToI128`
  - `LowerFormalArguments`
  - `LowerCall`
  - `LowerReturn`
- z/OS/XPLINK helpers:
  - `getADAEntry`
  - `getzOSCalleeAndADA`
  - XPLINK-specific varargs and dynamic stack allocation paths.
- Compare lowering pipeline:
  - `getCmp`
  - `emitCmp`
  - `emitSETCC`
  - adjustment helpers for zero compares, subword memory-immediate compares, subtraction reuse, `FNEG`, `LTGFR`, truncating loads, test-under-mask, and i128 vector compares.
- Vector lowering:
  - `lowerVectorSETCC`
  - `getVectorCmp`
  - `GeneralShuffle`
  - `PermuteForms`
  - `buildVector`
  - `lowerBUILD_VECTOR`
  - `lowerVECTOR_SHUFFLE`
- Atomic lowering:
  - IR expansion policy functions
  - `lowerATOMIC_LOAD_OP`
  - `lowerATOMIC_LOAD_SUB`
  - `lowerATOMIC_CMP_SWAP`
  - `getTargetMMOFlags`
- Stack/runtime lowering:
  - `lowerDYNAMIC_STACKALLOC_ELF`
  - `lowerDYNAMIC_STACKALLOC_XPLINK`
  - `lowerSTACKSAVE`
  - `lowerSTACKRESTORE`
  - `emitEHSjLjSetJmp`
  - `emitEHSjLjLongJmp`

Dependencies:
- SystemZ backend headers: calling conventions, constant-pool values, machine-function info, target machine/subtarget/register/frame info.
- LLVM CodeGen infrastructure: `SelectionDAG`, `TargetLowering`, `CCState`, `MachineFunction`, `MachineInstrBuilder`, register classes, `MachineMemOperand`.
- LLVM IR constructs: globals, aliases, intrinsics, atomic instructions, function attributes.
- Generated calling convention include: `SystemZGenCallingConv.inc`.

Integration role:
- This is a core backend lowering file. It determines which LLVM DAG operations remain legal, which are expanded generically, and which become SystemZ-specific DAG nodes.
- It encodes ABI details for ELF and z/OS XPLINK64, including register assignment, stack slots, varargs save areas, ADA handling, return-address/frame-address behavior, and TLS access sequences.
- It feeds instruction selection by creating `SystemZISD::*` nodes with explicit condition-code masks, register-pair semantics, vector permute forms, and memory intrinsic nodes.

Risks and edge cases:
- ABI-sensitive paths are numerous: narrow integer extension, varargs register counts, right-justified stack args, XPLINK64 ADA/callee descriptors, and mixed pointer-size address-space casts.
- Strict FP handling is threaded through compare and vector compare lowering; non-strict optimizations such as `FNEG` reuse are deliberately avoided for strict comparisons.
- Atomic subword operations depend on word alignment, bit rotation, and compare-and-swap loops; incorrect shift/mask logic would be memory-model visible.
- i128 behavior varies sharply with vector legality and vector enhancement level, including special compare/select/arithmetic paths.
- Vector shuffle lowering is complex and pattern-driven; undef redistribution and zero-vector unpack preparation can affect correctness if byte masks are mishandled.
- z/OS and ELF paths diverge in call lowering, globals, TLS, varargs, stack allocation, exception registers, and return address registers.

Study notes:
- Start with the constructor to understand the backend’s legal/custom/expand matrix.
- Then trace `LowerCall`, `LowerFormalArguments`, and `LowerReturn` with `SystemZGenCallingConv.inc` nearby, since many later helpers assume those ABI assignments.
- For comparisons, read `getCmp` as the dispatcher and each `adjust*` helper as a peephole that reshapes operands before `emitCmp`.
- For vector work, `GeneralShuffle` and `PermuteForms` are the main map from generic shuffles/build-vectors to SystemZ vector instructions.
- For atomics, distinguish full-width native forms from subword CAS-loop lowering and i128 wrapper lowering.
