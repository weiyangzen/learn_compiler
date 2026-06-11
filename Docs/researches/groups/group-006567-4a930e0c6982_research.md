## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfo.td`

Core RISC-V TableGen hub for the backend. It defines target-specific SelectionDAG nodes (`RVSDNode`, call/return/CSR/address/TLS/probing nodes), operand classes/immediate validators, base instruction templates, the RV32I/RV64I instruction set, assembler pseudos/aliases, `.insn` directive forms, and a large set of SelectionDAG/GlobalISel patterns.

Important symbols/configuration:
- `RVSDNode` adds target-specific `TSFlags` bits for passthru/mask operands.
- Custom DAG nodes cover calls (`riscv_call`, `riscv_tail`), returns, `riscv_selectcc`, `riscv_brcc`, CSR access nodes, address materialization (`riscv_hi`, `riscv_add_lo`, `riscv_lla`), stack probing, pair packing/splitting, and guarded indirect control flow.
- Operand machinery is extensive: `RISCVUImmOp`, `RISCVSImmOp`, specialized immediates like `simm12_lo`, `bare_simm13_lsb0`, `simm21_lsb0_jal`, `csr_sysreg`, `uimmlog2xlen`, and parser-only symbol operands for calls/TLS/pseudo jumps.
- Base instruction templates (`Load_ri`, `Store_rri`, `ALU_ri`, `ALU_rr`, `CSR_ir`, `Priv`, etc.) centralize opcode forms, side-effect flags, and scheduling classes.

Dependencies/integration:
- Includes all major sub-target files: formats, M/A/F/D/Q/Z* extensions, compressed/vendor extensions, and `RISCVInstrGISel.td`.
- Pattern definitions here are the common substrate used by extension files (`LdPat`, `StPat`, `SelectCC_GPR_rrirr`, shift-mask helpers, W-op predicates, etc.).
- Many parser/decoder hooks are external C++ methods referenced by name (`parseFenceArg`, `decodeUImmOperand`, `selectAddrRegImm`, `renderFrameIndex`, etc.).

Risks:
- This file is the central ABI/encoding contract for base instructions and assembly syntax; small predicate or operand changes can affect parsing, printing, compression eligibility, relaxations, and instruction selection simultaneously.
- Several pseudos intentionally model multi-instruction sequences with approximate `Size`/`Sched`; backend changes must remember later expansion phases.
- Many patterns depend on subtle semantic helpers (`HasOneUse`, `hasAllWUsers`, `orDisjoint`, sign/zero extension facts). Reordering or broadening patterns can cause missed compression or wrong-code in RV64 W-forms.

Study notes:
- Read this file as three layers: operand/type system, concrete instruction definitions, then legalization/selection patterns.
- The base load/store/arithmetic templates and `Pat*` helpers are reused heavily by extension files; understanding them pays off across the target.
- The split between parser-visible pseudos (`PseudoCALL`, `PseudoTAIL`, `PseudoLLA`, `.insn` aliases) and codegen-only pseudos is especially important for assembler/disassembler behavior.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoA.td`

Defines atomic extension support for RISC-V A/Zalrsc/Zaamo: real LR/SC/AMO instructions, atomic load/store lowering patterns, AMO selection by memory ordering, and fallback pseudos for operations not directly covered by hardware subsets.

Important symbols/configuration:
- `ordering` is a dedicated operand type for pseudo atomic sequences.
- Instruction templates:
  - `LR_r`, `SC_r`, `AMO_rr` plus `*_aq_rl` multiclasses generate plain, `.aq`, `.rl`, and `.aqrl` variants.
  - Predicates cleanly separate `HasStdExtZalrsc`, `HasStdExtZaamo`, `HasStdExtA`, `HasStdExtZtso`, and `IsRV64`.
- Atomic load/store PatFrags (`relaxed_load`, `acquiring_load`, `seq_cst_load`, etc.) encode ordering properties for pattern matching.
- `AMOPat` selects hardware AMOs, choosing AQ/RL bits unless `Ztso` allows plain forms.

Dependencies/integration:
- Reuses base templates and helpers from `RISCVInstrInfo.td`: `LdPat`, `StPat`, `PatGprGpr`, `Load_ri`, `Store_rri`, register classes, and predicates like `HasAtomicLdSt`.
- Comments explicitly defer fence insertion semantics to `RISCVTargetLowering::{emitLeadingFence, emitTrailingFence}`; this file assumes AtomicExpand has already normalized atomic load/store forms.
- Pseudos like `PseudoAtomicLoadAdd32`, `PseudoCmpXchg32`, and masked variants are selection endpoints for later custom expansion in C++.

Risks:
- Ordering constants passed as immediates to pseudos must stay synchronized with LLVM `AtomicOrdering`; this is called out explicitly and is easy to break silently.
- Feature-split logic is subtle: some operations require `Zaamo`, some only `Zalrsc`, and `Ztso` changes which encoding variant is selected.
- Fallback pseudo sequences have explicit `Size` estimates and early-clobber constraints; expansion bugs could corrupt scratch register use or mis-estimate branch/layout cost.

Study notes:
- Separate the file mentally into three cases: native LR/SC, native AMOs, and synthesized pseudo-atomics.
- The masked atomic intrinsics map only to pseudo forms here; that is a useful signpost for where custom inserter logic must exist elsewhere.
- The file documents that “atomic load/store” lowering to ordinary loads/stores is only enabled when atomic support is present, to avoid libcalls/inline-atomics mismatches.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoC.td`

Compressed-instruction (`Zca` plus `Zcf`/`Zcd`) TableGen file. It defines compressed immediates/operands, 16-bit instruction encodings, assembler aliases, `.insn` compressed directive forms, and the compression patterns used by the compression backend.

Important symbols/configuration:
- Specialized compressed immediates are central: `uimmlog2xlennonzero`, `simm6`, `simm6nonzero`, `c_lui_imm`, `uimm7_lsb00`, `uimm8_lsb000`, `bare_simm9_lsb0`, `uimm10_lsb00nonzero`, `simm10_lsb0000nonzero`, `bare_simm12_lsb0`.
- Instruction templates (`CStackLoad`, `CStackStore`, `CLoad_ri`, `CStore_rri`, `Bcz`, `Shift_right`, `CA_ALU`) encapsulate 16-bit quadrant-specific layouts.
- Main instruction set includes compressed integer core ops, stack loads/stores, compressed branches/jumps, and RV64-only `C_LD`/`C_SD`/`C_ADDIW`/`C_SUBW`/`C_ADDW`.
- Separate blocks add floating compressed instructions for `Zcf` and `Zcd`.

Dependencies/integration:
- Built directly on base file operands/classes like `RISCVOp`, `SImmAsmOperand`, `BareSImmNLsb0AsmOperand`, `Load_ri`-compatible register classes, and predicates such as `HasStdExtZca`.
- `.insn_c*` aliases parallel the non-compressed `.insn` support from the base file.
- `CompressPat` rules are ordered to match the ISA manual listing and feed the compression backend, not normal SelectionDAG lowering.

Risks:
- Immediate encodings are highly bit-fragmented; changing operand predicates or bit assignments can easily desynchronize parser, encoder, decoder, and compression legality.
- Many patterns are marked `isCompressOnly`; these exist purely to help compression and can be surprising if reused carelessly.
- RV32/RV64 and Zca/Zcf/Zcd gating is dense; compressed FP availability is especially easy to misread.

Study notes:
- The bottom half is as important as the instruction defs: `CompressPat` rules document exactly which 32-bit forms LLVM expects to fold into 16-bit encodings.
- The file distinguishes parser-visible alternates (`PseudoC_ADDI_NOP`, legacy `c.slli64` aliases, hint mnemonics) from actual compressed opcodes.
- Compressed branch/jump immediates use separate operand types from base ISA branches; do not assume reuse.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoD.td`

Double-precision floating-point extension file, covering standard `D` and register-integer variants `Zdinx`/RV32 `IN32X`. It defines f64-specific DAG nodes, operand/register abstractions, concrete instructions, aliases, and lowering/patterns for arithmetic, conversions, comparisons, loads/stores, and RV32 pair-move support.

Important symbols/configuration:
- DAG nodes `RISCVBuildPairF64` and `RISCVSplitF64` bridge RV32 soft-float style two-GPR transfers and have `GINodeEquiv` mappings for GlobalISel merge/unmerge.
- `ExtInfo` instances `DExt`, `ZdinxExt`, `Zdinx32Ext` parameterize the same instruction families over true FP registers vs integer-backed FP register classes (`FPR64`, `FPR64INX`, `FPR64IN32X`).
- Real instructions span `FLD`/`FSD`, FMA, arithmetic, sqrt, sign-injection, min/max, comparisons, class, int/float conversions, and RV64 `FMV_X_D`/`FMV_D_X`.
- Assembler pseudo/alias layer provides `fmv.d`, `fabs.d`, `fneg.d`, non-canonical `fgt.d`/`fge.d`, and quiet compare pseudos.

Dependencies/integration:
- Heavily depends on generic FP templates from `RISCVInstrInfoF.td`: `ExtInfo`, `FPLoad_r`, `FPStore_r`, `FPALU_rr_m`, `FPUnaryOp_r_frm_m`, `PatSetCC_m`, `PseudoFROUND`, `SelectCC_GPR_rrirr`.
- Uses base helpers like `LdPat`, `StPat`, integer extension predicates (`sexti32`, `zexti32`), and register classes from the base file.
- RV32 Zdinx loads/stores either use dedicated pseudos (`PseudoRV32ZdinxLD/SD`) or, when `Zilsd` is present, regular `LD_RV32`/`SD_RV32` patterns.

Risks:
- The same opcode families are emitted under multiple predicate/decoder namespaces; mistakes in `ExtInfo` wiring can misbind parser/register classes without obvious local errors.
- Strict/non-strict compare lowering is subtle: quiet vs signaling equality uses different synthesized sequences.
- RV32-specific pair transfer pseudos are only present under `HasStdExtD, NoStdExtZfa, IsRV32`; this indicates nontrivial custom inserter logic and compatibility constraints.

Study notes:
- Read the file by extension family (`D`, `Zdinx RV64`, `Zdinx RV32`) rather than instruction mnemonic; most patterns are duplicated systematically across those variants.
- Conversion patterns are split by XLEN because LLVM tracks sign-extension knowledge differently on RV64.
- `fcanonicalize` lowering through `FMIN_D rs, rs` is explicitly codified and worth remembering.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoF.td`

Foundation for scalar single-precision FP and `Zfinx`. It defines common FP DAG nodes, the reusable `ExtInfo` abstraction used by higher FP files, rounding-mode operands, FP instruction templates, all F-extension instruction families, assembler aliases, and most generic FP codegen patterns.

Important symbols/configuration:
- Key target DAG nodes include `riscv_fclass`, `riscv_fround`, `riscv_fsgnjx`, RV64-specific move/conversion tracking nodes (`riscv_fmv_w_x_rv64`, `riscv_fmv_x_anyextw_rv64`, `riscv_fcvt_w_rv64`, `riscv_fcvt_wu_rv64`, strict variants), and semantic min/max nodes.
- `ExtInfo` is the central abstraction for parametrizing FP instruction families over standard FP registers (`FExt`) and integer-register FP (`ZfinxExt`).
- Rounding mode operands are explicit: `frmarg` and `frmarglegacy` support optional parsing/printing and legacy default-to-`rne` behavior for compatibility.
- Reusable instruction templates (`FPFMA_rrr_frm`, `FPALU_rr(_frm)`, `FPUnaryOp_r(_frm/_frmlegacy)`, `FPCmp_rr`, `PseudoFROUND`) are the backbone for F/D/Q/Zfh families.

Dependencies/integration:
- Depends on base integer/load/store machinery from `RISCVInstrInfo.td`.
- Supplies abstractions later reused by `RISCVInstrInfoD.td` and likely higher-precision/half-precision files.
- Many custom inserter/parser hooks are external: rounding mode parsing/printing/decoding, quiet compare pseudos, and `PseudoFROUND`.

Risks:
- `ExtInfo` couples predicates, decoder namespace, register classes, value types, and integer type width; errors here propagate to every FP extension file.
- The distinction between `frmarg` and `frmarglegacy` preserves old toolchain decode compatibility; changing defaults could break assembly round-tripping.
- RV64 uses target-specific nodes to preserve sign-extension facts around FP-to-int conversions; replacing them with generic nodes can cause duplicated or incorrect conversions.

Study notes:
- This file is both a concrete F-extension definition and the generic FP DSL for the rest of RISCV FP TableGen.
- Patterns are organized by semantic class: arithmetic, classification/sign ops, min/max, comparisons, moves, and conversions, each split across `F` and `Zfinx`.
- The comments around saturation, strict FP, and “anyext/signext tracking” are high-value because they explain why many target-specific DAG nodes exist at all.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoM.td`

Defines integer multiply/divide support for `Zmmul` and `M`, including custom DAG nodes for operations whose RV64 W semantics need explicit tracking, concrete instructions, and selection patterns/optimizations.

Important symbols/configuration:
- Target DAG nodes: `riscv_mulhsu`, plus RV64 W-form nodes `riscv_divw`, `riscv_divuw`, `riscv_remuw`.
- Native instructions are split cleanly:
  - `Zmmul`: `MUL`, `MULH`, `MULHSU`, `MULHU`, and RV64 `MULW`.
  - `M`: `DIV`, `DIVU`, `REM`, `REMU`, and RV64 `DIVW`, `DIVUW`, `REMW`, `REMUW`.
- All RV64 W-forms are marked `IsSignExtendingOpW = 1`, matching backend assumptions used elsewhere.

Dependencies/integration:
- Reuses base templates `ALU_rr`, `ALUW_rr`, pattern helpers `PatGprGpr`, and RV64-only helper fragments from `RISCVInstrInfo.td` such as `binop_allwusers`, `assertzexti32`, and `sexti32`.
- Integrates with generic selection by mapping standard SDNodes (`mul`, `sdiv`, `udiv`, `srem`, `urem`) where possible, and target-specific nodes where W-form semantics matter.

Risks:
- The custom RV64 W DAG nodes exist because generic matching is insufficient for defined/undefined behavior and sign-extension tracking; simplifying them away would risk wrong-code.
- Some patterns intentionally select full-width `DIVU`/`REMU` instead of `DIVUW`/`REMUW` when the surrounding mask proves equivalence; this is correct but non-obvious.
- The final RV64 `MULHU` pattern is a specialized optimization for zero-ext 32x32 multiply without `Zba`; it is easy to miss when debugging unexpected codegen.

Study notes:
- This file is compact but semantically dense: most complexity is in the pattern section, not the opcode declarations.
- The division/remainder W-form handling is the main thing to study if investigating RV64 legality/sign-extension issues.
- `HasStdExtZmmul` vs `HasStdExtM` is an important split: multiplication can exist without division.
