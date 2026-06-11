## `sources/llvm-project/llvm/lib/Target/ARM/ARMInstrMVE.td`

This chunk defines a large part of ARM MVE TableGen instruction coverage: predicable vector loads/stores, gather/scatter forms, VPT predicate setup, predicate select/not operations, low-overhead tail-predicated loop instructions, MVE memcpy/memset pseudos, spill/reload pseudos, and selection patterns for vector memory operations and bitcasts.

Important symbols and structure:

- `MVE_VLDRSTR_base` is the common predicable load/store encoding base. It sets instruction bits, `mayLoad`, `mayStore`, `hasSideEffects = 0`, and `validForTailPredication = 1`.
- `MVE_VLDRSTR_cs` and `MVE_VLDRSTR_cw` split contiguous same-size transfers from widening/narrowing transfers because their encodings differ.
- `MVE_VLDRSTR_*_m` multiclasses generate normal, pre-index, and post-index variants, including decoder hooks such as `DecodeMVE_MEM_1_pre`, `DecodeMVE_MEM_2_pre`, and `DecodeMVE_MEM_3_pre`.
- Gather/scatter forms are split into `[Rn,Qm]` offset-vector addressing via `MVE_VLDRSTR_rq` and `[Qm,#imm]` base-vector addressing via `MVE_VLDRSTR_qi`.
- Intrinsic selection patterns map `int_arm_mve_vldr_gather_*` and `int_arm_mve_vstr_scatter_*` nodes to the concrete MVE instructions.
- Mnemonic aliases normalize same-size memory/vector suffix variants, e.g. signed, unsigned, integer, and float suffixes become aliases when the bits are equivalent.
- `MVE_VPT*` classes define integer, unsigned, signed, scalar-register, and floating-point VPT encodings, all defining `VPR`.
- `MVE_VPST`, `MVE_VPSEL`, and `MVE_VPNOT` model predicate-state operations. `MVE_VPSEL` is also used for vector `vselect`, predicate-to-int/float conversions, and mask materialization.
- `MVE_DLSTP_*`, `MVE_WLSTP_*`, `MVE_LETP`, and `MVE_LCTP` define MVE low-overhead/tail-predicated loop instructions.
- `MVE_MEMCPYLOOPNODE` / `MVE_MEMSETLOOPNODE` plus `MVE_MEMCPYLOOPINST` / `MVE_MEMSETLOOPINST` are custom-inserter pseudos for lowering memory loops with tail predication.
- `MQQPRStore`, `MQQQQPRStore`, `MQQPRLoad`, `MQQQQPRLoad`, and `MQPRCopy` are pseudos for stack spill/reload and Q-register copies.

Dependencies visible in the chunk include ARM TableGen base classes such as `MVE_p`, `MVE_MI`, `t2LOL`, `t2PseudoInst`, register classes like `MQPR`, `MQQPR`, `MQQQQPR`, `VCCR`, `VPR`, `GPR`, `rGPR`, `tGPR`, predicates such as `HasMVEInt`, `HasMVEFloat`, `IsLE`, `IsBE`, and many address-mode operands including `taddrmode_imm7`, `t2addrmode_imm7`, `mve_addr_rq_shift`, and `mve_addr_q_shift`.

Integration role: this file is a core instruction-selection and encoding source for LLVM’s ARM MVE backend. It feeds TableGen-generated assembler/disassembler, MC encoding, instruction definitions, aliases, and SelectionDAG pattern matching. The load/store patterns bridge LLVM IR/SelectionDAG nodes such as loads, stores, masked loads/stores, truncating stores, extending loads, gathers, scatters, and bitcasts to concrete MVE opcodes.

Risks and subtleties:

- Predicated MVE loads use `vpred_n` and zero inactive lanes; patterns rely on passthrough being zero via `ARMvmovImm 0`.
- Endianness handling is explicit. Big-endian unaligned loads/stores and many bitcasts require `MVE_VREV*` fixups, while little-endian often maps directly.
- Alignment PatFrags gate legal selection for 16/32-bit memory operations; incorrect alignment predicates could select invalid or suboptimal instructions.
- Gather/scatter scaled vs unscaled naming is encoded by `_u` suffixes for wider-than-byte memory sizes, but byte variants intentionally have no separate scaled form.
- Writeback variants have extra output operands and constraints such as `$addr.base = $wb`; these must remain consistent with decoder methods and operand definitions.
- Some pseudos use custom inserters and define `CPSR`, so lowering correctness depends on later C++ backend code not visible here.

Study notes: read this chunk as a TableGen compression layer. Most concrete instructions come from multiclasses, so understanding `MVE_VLDRSTR_base`, address operand classes, and `MVEVectorVTInfo` use is more important than reading each `defm` individually. Pay particular attention to where patterns require zero passthrough, where `HasMVEInt` is used even for some float-shaped vector operations, and where BE/LE pattern blocks intentionally diverge.
