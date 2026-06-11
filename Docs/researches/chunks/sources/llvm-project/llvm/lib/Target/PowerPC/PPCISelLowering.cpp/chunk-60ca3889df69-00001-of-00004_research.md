## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCISelLowering.cpp`

**Purpose:** Implements major portions of `PPCTargetLowering`, the PowerPC SelectionDAG lowering layer. This visible chunk configures legal/custom/expanded DAG operations by subtarget and ABI, recognizes vector shuffle/addressing patterns, lowers constants/globals/TLS/jump tables/block addresses, handles varargs/trampolines/inline asm, and begins formal/call argument lowering for PPC32 SVR4 and PPC64 SVR4.

**Important symbols/configuration:**
- Hidden `cl::opt`s tune backend behavior: preinc generation, unaligned loads/stores, sibling call optimization, jump table thresholds, perfect shuffle lowering, paired vector stores, AIX TLS model optimization limit, etc.
- `PPCTargetLowering::PPCTargetLowering` is the central capability matrix. It registers scalar/vector register classes and assigns `Legal`, `Custom`, `Expand`, `Promote`, or `LibCall` actions for many `ISD::*` opcodes based on `PPCSubtarget` features such as PPC64, SPE, Altivec, VSX, P8/P9/P10 vector support, PC-relative calls, MMA, paired vector memops, and AIX/ELF ABI.
- `initializeAddrModeMap()` maps PPC addressing forms (`AM_DForm`, `AM_DSForm`, `AM_DQForm`, `AM_PrefixDForm`) to `MemOpFlags`; this feeds instruction selection’s optimal load/store address matching.
- Shuffle recognizers include `PPC::isVPKUHUMShuffleMask`, `isVPKUWUMShuffleMask`, `isVPKUDUMShuffleMask`, `isVMRGLShuffleMask`, `isVMRGHShuffleMask`, `isVMRGEOShuffleMask`, `isVSLDOIShuffleMask`, `isSplatShuffleMask`, `isXXINSERTWMask`, `isXXSLDWIShuffleMask`, `isXXBR*ShuffleMask`, and `isXXPERMDIShuffleMask`.
- Address selectors include `SelectAddressRegReg`, `SelectAddressRegImm`, `SelectAddressRegImm34`, `SelectAddressRegRegOnly`, `SelectAddressPCRel`, and helpers for signed immediates and disjoint `OR` as address `ADD`.
- ABI lowering visible here includes `LowerFormalArguments_32SVR4`, `LowerFormalArguments_64SVR4`, `LowerVAARG`, `LowerVACOPY`, `LowerVASTART`, `LowerCall`, `LowerCall_32SVR4`, and the beginning of `LowerCall_64SVR4`.
- TLS lowering is split by ABI: `LowerGlobalTLSAddressAIX` and `LowerGlobalTLSAddressLinux`, with AIX-specific small TLS policy and local-dynamic to initial-exec optimization.
- Call/TCO helpers include `callsShareTOCBase`, `needStackSlotPassParameters`, `IsEligibleForTailCallOptimization_64SVR4`, `FinishCall`, descriptor indirect call preparation, TOC save/restore handling, and call opcode selection.

**Dependencies:** Heavy integration with LLVM CodeGen DAG APIs (`SelectionDAG`, `TargetLowering`, `CCState`, `MachineFunction`, `MachineFrameInfo`), PPC target descriptors/instruction info/register classes/subtarget state, IR types/globals/functions, MC/XCOFF symbols/sections, and target ABI calling convention tables from `PPCCallingConv.h`.

**Integration role:** This is a key bridge from target-independent LLVM IR/DAG nodes to PowerPC-specific machine DAG forms and ABI conventions. It determines what legalization does, what later PPC DAG-to-DAG instruction selection can match, how ABI-visible objects like arguments, return values, TLS addresses, TOC entries, jump tables, varargs, function descriptors, and tail calls are represented.

**Risks and sharp edges:**
- Constructor policy is highly feature-gated; incorrect subtarget predicates can silently select illegal instructions or miss profitable custom lowering.
- Endianness-sensitive vector shuffle recognizers are dense and easy to regress, especially where little-endian patterns swap operands.
- ABI paths diverge substantially across PPC32 SVR4, PPC64 ELFv1/v2, AIX, SPE, PC-relative, and descriptor/non-descriptor calls.
- TOC sharing and tail-call eligibility are correctness-sensitive; wrong assumptions can clobber TOC state or misuse stack parameter areas.
- TLS lowering has many relocation flag combinations; AIX small TLS paths also depend on object size and 32-bit/64-bit constraints.
- Address selection intentionally treats some provably-disjoint `OR`s as `ADD`s; correctness depends on `KnownBits` being sufficient.

**Study notes:**
- Start with the constructor to understand the target legality matrix; most later lowering choices assume those actions.
- Read the address mode comment before changing load/store patterns; changes likely require coordinated edits in `PPCISelLowering.h`, `PPCInstrInfo.td`, and DAG-to-DAG selectors.
- For ABI work, trace both formal argument lowering and call lowering together, since stack layout, register use, varargs save areas, and tail-call rules must match.
- For vector work, verify masks under both endian modes and feature levels; many helpers are intended for TableGen predicates.
- This chunk is partial: `LowerCall_64SVR4` continues beyond the provided text, so final call-lowering behavior cannot be fully summarized from this prompt alone.
