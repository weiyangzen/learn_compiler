## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/LegalizeIntegerTypes.cpp`

This chunk implements much of LLVM SelectionDAG integer type legalization: promoting illegal integer types to larger legal types and expanding oversized integers into low/high halves. It is part of `DAGTypeLegalizer` and sits behind target-specific legality decisions from `TargetLowering`.

Important entry points visible here are `PromoteIntegerResult`, `PromoteIntegerOperand`, `ExpandIntegerResult`, and `ExpandIntegerOperand`. Each dispatches on `ISD::*` opcodes and either rewrites the node, replaces side-effect results such as chains/glue/overflow flags, or records promoted/expanded mappings with `SetPromotedInteger` / `SetExpandedInteger`. Unsupported cases deliberately call `report_fatal_error`.

Core dependencies are `LegalizeTypes.h`, `TargetLowering`, `SelectionDAG`, `TargetLibraryInfo`, `StackMaps`, `KnownBits`, `DiagnosticInfoLegalizationFailure`, runtime libcall metadata via `RTLIB`, and DAG memory/atomic node classes such as `LoadSDNode`, `StoreSDNode`, `AtomicSDNode`, masked/vector-predicated load/store nodes, gather/scatter nodes, and vector reduction nodes.

Promotion logic preserves signedness and boolean conventions carefully. Signed operations use `SExtPromotedInteger`; unsigned operations use `ZExtPromotedInteger`; bitwise or “don’t care high bits” operations often use `GetPromotedInteger`. `SExtOrZExtPromotedOperands` chooses sign or zero extension based on target cost and known bits. Boolean masks are normalized through `PromoteTargetBoolean`, and compare result types are routed through `getSetCCResultType`.

The file handles many ABI and lowering-sensitive cases. Floating-point-to-integer and integer-to-floating conversions may become libcalls, with strict-FP variants preserving chains. `FPOWI`/`FLDEXP` promotion avoids blindly widening the exponent because that can violate libcall ABI expectations. Atomics may be promoted directly, converted to compare-swap forms, or expanded to outline/sync libcalls. Stackmaps and patchpoints promote operands conservatively while preserving chain/glue results.

Expansion logic splits integer values into low/high pieces and reconstructs operations over halves. Arithmetic expansion handles add/sub carry forms, overflow-producing ops, multiply, divide/remainder libcalls, fixed-point multiply/divide, saturating arithmetic, shifts, rotates, funnel shifts, carry-less multiply, min/max, compares, loads/stores, atomics, and vector reductions. Endianness is explicit in load/store, `VAARG`, vector bitcasts, and split-vector cases.

Notable implementation patterns:
- Chain-result nodes call `ReplaceValueWith` for old chain users.
- Multi-result nodes often replace secondary results manually before returning the primary legalized value.
- Vector-predicated opcodes preserve mask and EVL operands.
- Big-endian paths frequently require swaps, shifts, or different memory offsets.
- Illegal `llvm.read_register` / `llvm.write_register` integer types emit `DiagnosticInfoLegalizationFailure` and return poison or chain-compatible fallback values.

Risks and sharp edges include many target-hook-dependent branches, incomplete TODO/FIXME areas, and explicit unsupported cases. Visible comments call out missing scalable-vector scalarization, missing VP-aware promoted integer helpers, no `VP_ANY_EXTEND` / `VP_SIGN_EXTEND_INREG`, unusual stack-store/load bitcast fallback, potential undefined shifts in one generic shift expansion path, and unresolved issues for non-constant expanded `STACKMAP` operands at the chunk end.

Study notes: read this file as a matrix of “operation semantics × illegal type action.” The key is not just changing the type, but preserving the original operation’s high-bit meaning, flags, memory chain behavior, boolean representation, and target ABI. The dispatch tables are useful maps of which SelectionDAG opcodes have bespoke legalization rules, while helpers like `PromoteSetCCOperands`, `IntegerExpandSetCCOperands`, `ExpandShiftByConstant`, and fixed-point helpers show the reusable legality-preserving transformations.
