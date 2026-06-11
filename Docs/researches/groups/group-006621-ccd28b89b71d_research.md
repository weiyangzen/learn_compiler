## `sources/llvm-project/llvm/lib/Target/X86/X86InstrArithmetic.td`

Purpose: central TableGen definition file for scalar integer arithmetic on X86. It defines real opcodes, pseudo-ops, EVEX/NDD/NF variants, scheduling metadata, and a large amount of selection/DAG pattern glue for arithmetic semantics.

Important symbols/configuration:
- `LEA*` and `PLEA*` define address-generation instructions plus pseudos that block optimizer deletion.
- `Mul`, `Div`, `IMul*`, `IMULZU*` multiclasses generate width-specific register/memory/immediate forms, with explicit implicit-register `Defs`/`Uses` for `AL/AX/EAX/RAX`, `DX/EDX/RDX`, and `EFLAGS`.
- `Inc/Dec`, `Neg/Not`, and the generic `ArithBinOp_RF`, `ArithBinOp_RFF`, `ArithBinOp_F` multiclasses generate most binary arithmetic families (`ADD/SUB/AND/OR/XOR/ADC/SBB/CMP/TEST`).
- Predicate splits like `NoNDD`, `HasNDD`, `HasNDDI`, `In64BitMode`, `UseIncDec`, `HasBMI`, `HasEGPR` control instruction availability and encoding families.
- Relocation-immediate pattern multiclasses (`*_relocImm_Pats`) wire special immediate operand kinds into normal arithmetic encodings.

Dependencies/integration:
- Heavily depends on shared X86 TableGen infrastructure: generic instruction classes (`I`, `RI`, `UnaryOp*`, `BinOp*`, `ITy`), register classes, memory operand types, scheduling resources (`WriteALU`, `WriteIMul*`, `WriteDiv*`), and SDNodes such as `X86add_flag`, `X86cmp`, `X86adc_flag`.
- Integrates directly with instruction selection by attaching `Pat` patterns and with later scheduling/itineraries via `SchedRW`.
- `X86InstrAsmAlias.td` consumes many of these concrete instruction names for user-facing asm aliases.

Risks:
- The file is very variant-dense; adding a new arithmetic form requires keeping legacy, EVEX, NF, NDD, memory, immediate, and 64-bit gating consistent.
- Many semantics rely on accurate implicit `Defs`/`Uses` and `EFLAGS` modeling; mistakes here can silently break register allocation or flag-dependent transforms.
- Several sections use ordering-sensitive patterns and comments explicitly call this out, so rearranging defs can change selection quality.

Study notes:
- Read it as layered generation: small helper classes -> multiclasses -> concrete `defm` families -> special-case `Pat` rules.
- The three generic arithmetic multiclasses are the main abstraction boundary for understanding how most add/sub/logic instructions are produced.
- `LEA`, `MULX`, `ANDN`, `ADCX/ADOX` are useful “special cases” showing how the backend models instructions that do not fit the generic arithmetic templates.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrAsmAlias.td`

Purpose: defines assembler-syntax aliases and mnemonic canonicalization for the X86 backend, mapping many accepted textual spellings onto canonical instruction records.

Important symbols/configuration:
- `InstAlias` entries provide operand-structured aliases, often mode-gated with `Requires<[...]>`.
- `MnemonicAlias` and helper classes like `CondCodeAlias` / `IntegerCondCodeMnemonicAlias` canonicalize alternate mnemonic spellings.
- Multiclasses such as `CMPCCXADD_Aliases`, `CCMP_Aliases`, `CTEST_Aliases`, `CMOV_SETCC_Aliases`, and `CFCMOV_Aliases` mass-generate conditional alias families.
- The file covers both AT&T and Intel syntax variants, including explicit variant tags like `"att"` and `"intel"`.

Dependencies/integration:
- Depends on concrete instruction names defined elsewhere (`IMUL16rri`, `DIV64m`, `SETCCr_EVEX`, `CMOV64rr_ND`, etc.), so it is a consumer layer over backend opcode definitions.
- Integrates with the assembler/parser/disassembler-facing frontend of LLVM MC by broadening accepted syntax without changing underlying encodings.
- Uses backend predicates like `In64BitMode`, `Not64BitMode`, `HasCMOV`-related mode gating indirectly through referenced instructions.

Risks:
- Alias ambiguity is a recurring concern; many aliases exist specifically to bias parsing toward the intended encoding or immediate width.
- Because aliases map multiple spellings onto one instruction, reordering or adding overlapping aliases can affect parser resolution unexpectedly.
- Some comments document known imperfections, e.g. `push`/`pop` sizing behavior in AT&T syntax.

Study notes:
- This file is best read as parser policy, not ISA semantics.
- The conditional-code alias generators are the key compression mechanism; they explain why so many alternate condition mnemonics are accepted.
- The `imul`, `div/idiv`, `test`, string-op, and `xchg` aliases are useful examples of how the frontend exposes implicit operands more ergonomically than the underlying instruction definitions do.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrBuilder.h`

Purpose: small C++ helper header for constructing and decoding X86 machine-instruction memory operands in the canonical 5-operand form used by LLVM’s X86 backend.

Important symbols/configuration:
- `X86AddressMode` models a generalized X86 address: base register or frame index, `Scale`, `IndexReg`, `Disp`, optional `GlobalValue`, `GVOpFlags`, and `CP`.
- `X86AddressMode::getFullAddress()` serializes the address into `MachineOperand`s in backend operand order: base, scale, index, displacement/global, segment.
- `getAddressFromInstr()` reconstructs an `X86AddressMode` from an existing `MachineInstr` operand slice.
- Builder helpers include `addDirectMem`, `setDirectAddressInInstr`, `addOffset`, `addRegOffset`, `addRegReg`, `addFullAddress`, `addFrameReference`, and `addConstantPoolReference`.

Dependencies/integration:
- Depends on core codegen classes: `MachineInstr`, `MachineInstrBuilder`, `MachineOperand`, `MachineMemOperand`, `MachineFrameInfo`, `MachineFunction`, `MCInstrDesc`.
- `addFrameReference()` also creates and attaches a `MachineMemOperand`, making it relevant to alias analysis, stack object sizing, and memory effects.
- Used as a convenience layer during late backend instruction construction rather than during TableGen isel specification.

Risks:
- The operand order is fixed and easy to misuse; incorrect manual construction elsewhere would produce subtly invalid X86 addresses.
- `getAddressFromInstr()` only handles global-vs-immediate displacement in the visible code; other operand kinds would need care outside this snippet.
- `CP` exists in the struct but is not consumed in the shown helpers, so users need to understand whether constant-pool-related state lives elsewhere.

Study notes:
- The main invariant to remember is “every X86 memory operand is five machine operands.”
- `addFrameReference()` is the most semantically rich helper because it also synthesizes `MachineMemOperand` metadata.
- This file is a backend utility, not an instruction-definition file; it complements the `.td` files by making emitted `MachineInstr`s easier to build correctly.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrCMovSetCC.td`

Purpose: defines conditional move, conditional-load/store move (`cfcmov` family), `setcc`/`setzucc`, and related selection patterns for condition-code-driven scalar operations.

Important symbols/configuration:
- `Cmov` multiclass emits normal register/memory CMOV forms, including NDD variants via the `ndd` parameter.
- `Cfcmov` multiclass defines “conditional false/zero-source move” style instructions for register, memory, and memory-destination forms, gated by `HasCMOV`, `HasCF`, and 64-bit mode.
- `inv_cond_XFORM` computes the opposite branch condition and is used to swap load operands while preserving semantics.
- `SETCCr`, `SETCCm`, `SETZUCCr`, `SETZUCCm`, `SETCCr_EVEX`, `SETCCm_EVEX` model legacy and EVEX-promoted setcc families.
- `SALC` is included as an undocumented instruction with explicit `AL`/`EFLAGS` behavior.

Dependencies/integration:
- Depends on X86-specific SDNodes like `X86cmov`, `X86setcc`, `X86cload`, `X86cstore`, plus shared instruction templates (`ITy`, `I`) and scheduling classes (`WriteCMOV`, `WriteSETCC`).
- Integrates with instruction selection through direct `Pat` rules for folded loads, inverted conditions, and `cfcmov` lowering from generalized conditional move/load/store nodes.
- `X86InstrAsmAlias.td` later exposes many of these definitions under textual aliases.

Risks:
- Correct condition inversion is critical; the load-folding patterns rely on `inv_cond_XFORM` being exact.
- `ForceDisassemble`/`isCodeGenOnly` combinations indicate these records serve backend codegen and decoder stability needs simultaneously, which can complicate maintenance.
- Legacy vs EVEX `setcc` preference is controlled by predicates such as `PreferLegacySetCC` and `PreferNoLegacySetCC`; changing predicate policy can alter emitted encodings broadly.

Study notes:
- Separate the concepts: `cmov` preserves one of two data values, `cfcmov` specializes a zero/conditional-load/store pattern, and `setcc` materializes a boolean byte.
- The operand-swapped folded-load patterns are the most important non-obvious logic in the file.
- This file is the condition-code counterpart to the broader arithmetic machinery in `X86InstrArithmetic.td`.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrCompiler.td`

Purpose: large backend support file for compiler-only pseudos and instruction-selection patterns. It bridges generic DAG operations, ABI/runtime hooks, atomic lowering, tail calls, TLS, EH, stack adjustment, and many peephole-style instruction-selection rewrites into X86-specific machine instructions.

Important symbols/configuration:
- Pseudos for call frame manipulation (`ADJCALLSTACK*`), varargs (`VASTART_SAVE_XMM_REGS`, `VAARG_*`), dynamic/segmented/probed alloca, EH (`EH_RETURN*`, SjLj, `CATCHRET`, `CLEANUPRET`), Windows SEH metadata pseudos, KCFI, ASAN, and TLS operations.
- `MOV32r0`, `MOV32r1`, `MOV32r_1`, `MOV32ri64`, `MOV*ImmSExti8` are materialization pseudos used for code-size or rematerialization choices.
- `CMOVrr_PSEUDO` handles select lowering for types that lack direct machine support or need custom insertion.
- Lock/atomic families (`LOCK_*`, `LCMPXCHG*`, `LXADD`, release/atomic-load patterns) provide codegen-only read-modify-write lowering and map atomic DAG nodes to concrete X86 encodings.
- A large tail section implements DAG pattern tuning: zero/sign extension, truncation, parity/h-register tricks, LEA-friendly OR-as-ADD pseudos, immediate peepholes, shift-mask elimination, bit-test instruction formation, and EFLAGS-defining arithmetic pattern families.

Dependencies/integration:
- Deeply tied to custom X86 DAG nodes (`X86callseq_*`, `X86cmov`, `X86lock_*`, `X86tls*`, `X86SegAlloca`, `X86ProbedAlloca`, `X86call`, `X86tcret`, etc.).
- Consumes concrete instruction defs from arithmetic/shift/move files and exposes compiler-only pseudos that later passes or custom inserters expand.
- Integrates with ABI/runtime lowering paths: TLS, stack probing, Windows unwind info, segmented stacks, sanitizer/KCFI instrumentation, and tail-call lowering.

Risks:
- This file mixes many backend phases: instruction selection patterns, post-isel pseudos, custom inserter hooks, and MC-lowering placeholders. Changes can have wide, phase-specific effects.
- Several patterns rely on exact predicate partitioning (`NoNDD` vs `HasNDD`, `UseIncDec`, code model flags, PIC/static flags, calling-convention flags), so feature gating drift is a real maintenance hazard.
- Many rewrites are profitability hacks or encoding tricks; they are semantically correct only under documented assumptions such as implicit zero-extension, masked shift counts, or code-model guarantees.

Study notes:
- Read it in blocks: compiler pseudos first, then atomic/lock lowering, then general DAG peepholes.
- The `EFLAGSDefiningPats` multiclass is the main “bulk connector” from generic arithmetic DAG nodes into the arithmetic instruction families defined elsewhere.
- This file captures much of the backend’s policy rather than the ISA itself: code-size tradeoffs, calling-convention lowering, pseudo expansion points, and selection-time canonicalization.
