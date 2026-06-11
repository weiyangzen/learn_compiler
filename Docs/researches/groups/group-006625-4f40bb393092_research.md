## `sources/llvm-project/llvm/lib/Target/X86/X86InstrSVM.td`
- Purpose: defines AMD SVM system instructions for the X86 backend as TableGen records; this is assembler/disassembler and MC/codegen metadata, not optimizer logic.
- Important symbols/config: `VMMCALL`, `STGI`, `CLGI`, `SKINIT`, `VMRUN{32,64}`, `VMLOAD{32,64}`, `VMSAVE{32,64}`, `INVLPGA{32,64}`. All are grouped under `let SchedRW = [WriteSystem]`.
- Dependencies: relies on generic X86 TableGen helpers like `I`, `TB`, `Requires`, register names (`EAX`, `RAX`, `ECX`), and mode predicates `Not64BitMode` / `In64BitMode`.
- Integration role: contributes instruction encodings, asm strings, implicit register uses, and mode gating to the generated X86 instruction tables. `Uses` captures architecturally implicit operands for correctness in asm parsing/disassembly and machine modeling.
- Risks: these definitions have empty semantic patterns (`[]`), so they are primarily descriptive; if implicit defs/uses or predicates are incomplete, backend consumers may mis-model side effects. `INVLPGA64` uses `[RAX, ECX]` rather than `RCX`, which is intentional-looking but worth double-checking when tracing operand width conventions.
- Study notes: compare with `X86InstrVMX.td` and `X86InstrTDX.td` to see the common pattern for privileged virtualization instructions: fixed opcode/mrm, `WriteSystem`, and mode-specific 32/64-bit variants.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrShiftRotate.td`
- Purpose: central definition site for scalar shift/rotate instructions, their NDD/EVEX/NF variants, selection DAG patterns, and BMI2 non-destructive alternatives.
- Important symbols/config: `ShiftRotate` and `ShiftRotate_NF` multiclasses generate `SHL/SHR/SAR/ROL/ROR/RCL/RCR` families across register, memory, imm8, `CL`, one-bit, NDD, EVEX, and NF forms. `Shlrd*` classes and `Shlrd` multiclass generate `SHLD`/`SHRD`. BMI2 support is added via `RORX`, `SARX`, `SHRX`, `SHLX`.
- Dependencies: heavily depends on utility templates from `X86InstrUtils.td` such as `BinOpRI8U_R`, `UnaryOpR_RF`, `BinOpRC_R`, `BinOpMC_M`, `NDD`, `NF`, `PL`, plus scheduling resources like `WriteShift`, `WriteRotate`, `WriteSHDrri`.
- Integration role: this file is a major instruction-family generator. It encodes legality/predicates (`HasNDD`, `In64BitMode`, `HasBMI2`, `HasEGPR`), selection patterns for rotates by constants, load/store fold variants, and performance-driven pseudos like `SHLDROT*`.
- Risks: the file contains multiple assembler ambiguity workarounds (`DisassembleOnly` on `8r1_ND` and `8r1_NF_ND`) because `shlb %cl, %al` collides syntactically with a one-bit form. That means codegen/disassembly support is asymmetric and easy to regress. Pattern priority via `AddedComplexity` and predicate partitioning is also delicate.
- Study notes: start with `ShiftRotate`, then `ShiftRotate_NF`, then `Shlrd`, then the BMI2 section. The NDD convention here is a good concrete example of how EVEX-promoted scalar integer instructions are threaded through legacy instruction families.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrSystem.td`
- Purpose: defines privileged/system-facing X86 instructions, prefixes, control/debug/segment register moves, descriptor-table ops, MSR/XSAVE/CET/FSGSBase/INVPCID/PTWRITE/etc. for assembler, disassembler, and some intrinsic lowering.
- Important symbols/config: large clusters include timestamp/syscall/trap ops (`RDTSC`, `RDTSCP`, `TRAP`, `INT*`, `SYSCALL`), I/O (`IN*`, `OUT*`), control/debug register moves, segmentation ops, descriptor-table ops (`SGDT`, `LIDT`, `LLDT`, etc.), MSR ops (`RDMSR`, `WRMSR`, `URDMSR/UWRMSR`), CET ops, XSAVE family, FSGSBase, `INVPCID`, `RDPID`, `PTWRITE`, `PCONFIG`.
- Dependencies: uses the generic instruction templates from `X86InstrUtils.td` (`I`, `Ii8`, `RI`, `PseudoI`), predicates (`In64BitMode`, feature flags like `HasXSAVE`, `HasINVPCID`, `HasPTWRITE`), and numerous target intrinsics (`int_x86_*`) for semantic patterns.
- Integration role: this is a core declarative database for non-ordinary instructions. It exposes feature gating, implicit register clobbers/uses, scheduling class `WriteSystem`, and SelectionDAG patterns for intrinsics and special DAG nodes like `debugtrap`.
- Risks: semantic coverage is uneven by design. Many instructions have empty patterns and exist only for asm/disasm/MC, while others lower intrinsics directly. Missing or inaccurate `Defs`/`Uses` on privileged ops would be high impact because these instructions often communicate via implicit registers and flags. There are also many mode-split encodings and EVEX-promoted alternates that can drift.
- Study notes: read by functional block rather than top-to-bottom. The file shows LLVM’s pattern for modeling privileged instructions: explicit side effects, mode predicates, and intrinsic-backed records only where frontend/builtin exposure exists.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrTBM.td`
- Purpose: defines AMD TBM bit-manipulation instructions and combines them with selection patterns that recognize source-level bit tricks.
- Important symbols/config: `tbm_bextri` generates `BEXTRI32/64`; `tbm_binary_rm`/`tbm_binary_intr` generate unary-like instructions such as `BLCFILL`, `BLCI`, `BLCIC`, `BLCMSK`, `BLCS`, `BLSFILL`, `BLSIC`, `T1MSKC`, `TZMSK`. Top-level gating is `Predicates = [HasTBM]` with `Defs = [EFLAGS]`.
- Dependencies: uses XOP encoding helpers (`XOP`, `XOPA`, `XOP9`), generic templates (`I`, `Ii32`), load fragments (`loadi32`, `loadi64`), and custom pattern operators like `X86bextri`, `BEXTRMaskXForm`, `and_flag_nocf`.
- Integration role: beyond defining encodings, the file teaches instruction selection how to map canonical arithmetic/bitwise idioms to TBM instructions, including flag-producing forms. This is where backend profitability for TBM mostly lives.
- Risks: several comments note missing load-form patterns; current pattern coverage is register-heavy. Since many rules depend on exact DAG shapes (`add src, 1`, `not`, `sub -2, src`), upstream canonicalization changes can silently affect matching quality.
- Study notes: the second half is more important than the first for optimization behavior. The repeated flag and non-flag patterns show how LLVM preserves flag-sensitive instruction selection.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrTDX.td`
- Purpose: defines Intel TDX instruction encodings.
- Important symbols/config: 64-bit-only `SEAMCALL`, `SEAMRET`, `SEAMOPS` are gated by `Predicates = [In64BitMode]`; common `TDCALL` is always declared under `WriteSystem`.
- Dependencies: minimal; uses generic `I`, `TB`, `PD`, `MRM_*` encoding selectors, and scheduling class `WriteSystem`.
- Integration role: supplies MC/backend knowledge for TDX instructions without attaching SelectionDAG semantics. This mirrors the style used for other privileged ISA extension files.
- Risks: empty semantic patterns mean no direct codegen lowering path is declared here. Any frontend/builtin support would need separate wiring. Because the file is small, missing feature predicates would be especially easy to overlook.
- Study notes: compare with `X86InstrSVM.td` and `X86InstrVMX.td`; TDX is modeled as a thin declarative layer over common X86 instruction infrastructure.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrTSX.td`
- Purpose: models Intel TSX/RTM instructions and HLE prefixes.
- Important symbols/config: custom DAG node `X86xtest`; pseudo `XBEGIN` with `usesCustomInserter = 1`; real branch encodings `XBEGIN_2` and `XBEGIN_4`; pseudo `XABORT_DEF`; real instructions `XEND`, `XTEST`, `XABORT`; asm-parser-only prefixes `XACQUIRE_PREFIX`, `XRELEASE_PREFIX`.
- Dependencies: uses `Pseudo`, `Ii16PCRel`, `Ii32PCRel`, `Ii8`, `TB`, predicates like `HasRTM`, and intrinsics `int_x86_xbegin/xend/xabort`.
- Integration role: splits TSX support between IR-facing pseudos (`XBEGIN`) and real encodings emitted later, likely by custom inserter/lowering logic. `XABORT_DEF` exists purely to model `EAX` on the abort path.
- Risks: this file depends on external custom inserter behavior not shown here; the pseudo/real split is easy to misunderstand when debugging MIR or MC output. HLE prefixes are parser-only and intentionally not preferred in codegen.
- Study notes: follow `XBEGIN` carefully. It is the key example in this subset of a pseudo instruction used to represent structured control flow before final branch encoding selection.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrUtils.td`
- Purpose: foundational utility layer for X86 TableGen instruction definitions. It provides prefix/encoding marker classes, type metadata, operand-string helpers, pseudo bases, and a large library of reusable instruction templates.
- Important symbols/config: prefix/encoding markers (`TB`, `T8`, `TA`, `VEX`, `EVEX`, `REX_W`, `PD/XS/XD/PS`), helper traits (`DefEFLAGS`, `UseEFLAGS`, `DisassembleOnly`, `NDD`, `NF`, `PL`), scalar type descriptors (`Xi8/Xi16/Xi32/Xi64`), vector type descriptors (`X86VectorVTInfo`), and generic templates (`I`, `Ii8`, `ITy`, `BinOp*`, `UnaryOp*`, `RI`, `PseudoI`, etc.).
- Dependencies: this file sits under almost every other `.td` in the subset. Visible users include shift/rotate, system, TBM, VMX, XOP, and vector compiler patterns.
- Integration role: it is the abstraction boundary that keeps individual instruction files declarative. `ITy` and the `BinOp*/UnaryOp*` families encode consistent asm-string construction, immediates, load/store flags, scheduling defaults, NDD behavior, and implicit REX/opcode tweaks from `X86TypeInfo`.
- Risks: this layer is highly leverage-heavy. A small change to `NDD`, `ITy`, operand-order string helpers, or shared templates can alter hundreds of generated instructions. The mixed responsibilities also make it easy to miss interactions between asm syntax, predicates, scheduling, and patterns.
- Study notes: this is the best starting point before reading any specialized X86 `.td` file. In particular, understand `X86TypeInfo`, `NDD`, and `ITy`; most later files are thin parameterizations of those abstractions.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrVMX.td`
- Purpose: defines Intel VMX virtualization instructions.
- Important symbols/config: EPT/VPID invalidation (`INVEPT*`, `INVVPID*` plus EVEX 64-bit forms), VM entry/exit/control ops (`VMCALL`, `VMCLEARm`, `VMLAUNCH`, `VMRESUME`, `VMXOFF`, `VMXON`), pointer ops (`VMPTRLDm`, `VMPTRSTm`), field access ops (`VMREAD*`, `VMWRITE*`), and `VMFUNC`.
- Dependencies: uses generic templates from `X86InstrUtils.td`, mode predicates, `TB/T8/PD/XS`, `EVEX`, `NoCD8`, and `WIG`.
- Integration role: adds encoding/asm metadata for VMX instructions, including 32/64-bit splits and promoted EVEX forms for some invalidation instructions. The `mayLoad`/`mayStore` annotations on VMCS memory instructions matter for aliasing and scheduling.
- Risks: several instructions have unusual operand directionality (`VMREAD` memory-destination vs register source, `VMWRITE` inverse), so operand-order bugs are plausible. Like the SVM/TDX files, most records have no semantic patterns and are intended mainly for MC/asm support.
- Study notes: the file is structurally parallel to `X86InstrSVM.td`; focus on how VMX memory forms declare side effects and on the EVEX-promoted `INVEPT64_EVEX` / `INVVPID64_EVEX` encodings.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrVecCompiler.td`
- Purpose: provides compiler-only vector SelectionDAG patterns and pseudo-lowering helpers rather than concrete instruction definitions.
- Important symbols/config: extract/scalar-to-vector copy patterns; `subvector_subreg_lowering` for zero-index extract/insert via subregisters; `subvec_zero_lowering` for inserts into all-zero vectors using zeroing moves; `maskzeroupper` and a large set of AVX-512 mask widening/zero-extension patterns; `f128` load/store/bitwise-selection patterns choosing SSE/AVX/VLX variants.
- Dependencies: depends on many pre-existing register classes and instructions (`VR128`, `VR128X`, `VMOV*`, `KSHIFT*`, `KMOV*`, `COPY_TO_REGCLASS`, `EXTRACT_SUBREG`, `INSERT_SUBREG`) plus predicates such as `HasAVX512`, `HasVLX`, `HasBWI`, `HasDQI`.
- Integration role: improves instruction selection quality by replacing generic vector IR constructs with no-op subregister copies, zeroing moves, mask-register conversions, and preferred `f128` move/logic instructions.
- Risks: these are pattern-priority and target-feature sensitive rewrites, so subtle predicate mistakes can cause wrong-register-class selections or missed zero-extension assumptions. The mask-register section is especially dense and depends on upper-bit-zero reasoning.
- Study notes: read as a pattern cookbook. The subvector sections are valuable for understanding how LLVM avoids emitting real instructions when register-subregister relationships suffice.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrXOP.td`
- Purpose: defines AMD XOP vector instructions and their SelectionDAG mappings.
- Important symbols/config: reusable multiclasses for 2-op, 3-op, 4-op, immediate, and mixed memory/register forms (`xop2op`, `xop3op`, `xop4op`, `xopvpcom`, `xop_vpermil2`, etc.). Concrete families include `VPHSUB*`, `VPHADD*`, `VFRCZ*`, `VPROT*`, `VPSHA*`, `VPSHL*`, `VPMAC*`, `VPCOM*`, `VPPERM`, `VPCMOV`, `VPERMIL2*`.
- Dependencies: built atop `IXOP`, `IXOPi8`, `IXOPi8Reg`, VEX/XOP marker classes, vector scheduling resources, and many intrinsic or DAG operators (`int_x86_xop_*`, `rotl`, `X86vpsha`, `X86vpcom`, `X86vpermil2`).
- Integration role: this file is both encoding database and optimization hook. It defines real XOP instructions and adds pattern rules for higher-level vector idioms such as masked select (`VPCMOV`) or rotate-by-variable/immediate.
- Risks: operand-ordering is complex because many instructions are 3- or 4-source with asymmetric memory forms and disassembler-only reverse encodings. Several comments explicitly note limitations, e.g. missing TableGen patterning for one memory form. These are high-maintenance definitions.
- Study notes: start with the helper multiclasses, not the concrete defs. The recurring `rr/rm/mr/rrr/rrm/rmr` naming scheme is the key to navigating the file.

## `sources/llvm-project/llvm/lib/Target/X86/X86InterleavedAccess.cpp`
- Purpose: implements X86-specific lowering for supported interleaved load/store groups by rewriting IR shuffles into AVX-friendly shuffle/load/store sequences.
- Important symbols/config: class `X86InterleavedAccessGroup` owns `Inst`, `Shuffles`, `Indices`, `Factor`, `Subtarget`, `DL`, `Builder`. Public API is `isSupported()` and `lowerIntoOptimizedSequence()`. Top-level entry points are `X86TargetLowering::lowerInterleavedLoad` and `lowerInterleavedStore`.
- Dependencies: uses `X86Subtarget` feature checks (`hasAVX()`), IR construction (`IRBuilder`, `CreateShuffleVector`, `CreateAlignedLoad/Store`, `CreateGEP`), `MVT` shuffle-mask helpers (`createUnpackShuffleMask`, `narrowShuffleMaskElts`), and vector utilities like `concatenateVectors`.
- Integration role: this is target-specific legalization/combining logic for interleaved accesses. It recognizes narrow cases only:
  - Factor 4: 4x64-bit load/store and 8-bit stores of certain wide sizes.
  - Factor 3: selected 8-bit load/store sizes.
  It decomposes vectors, transposes/deinterleaves with shuffle masks, then replaces original shuffles or emits new wide stores.
- Risks: support is intentionally narrow and encoded with hard size checks (`384/768/1536`, `256/512/1024/2048`, etc.), so behavior is brittle to type-shape changes. The shuffle-mask algorithms are correct-by-construction but dense; lane assumptions are hard-coded around 128-bit and 256-bit behavior. Pointer address space is rejected for loads, and GEP generation explicitly lacks `inbounds` handling.
- Study notes: the core flow is `isSupported` -> `decompose` -> one of `transpose_4x4` / `interleave8bitStride4*` / `interleave8bitStride3` / `deinterleave8bitStride3` -> replacement/store emission. If debugging a missed optimization, start at `isSupported()` and the exact vector bit-width checks.
