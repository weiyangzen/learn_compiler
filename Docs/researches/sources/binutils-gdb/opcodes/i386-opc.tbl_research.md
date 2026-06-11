# Research: sources/binutils-gdb/opcodes/i386-opc.tbl

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/opcodes/i386-opc.tbl`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/i386-opc.tbl/chunk-9ab69889500b-00001-of-00002_research.md` |
| 2 | 262144-288089 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/i386-opc.tbl/chunk-9ab69889500b-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-9ab69889500b-00001-of-00002`

## `sources/binutils-gdb/opcodes/i386-opc.tbl`

Partial view of the master x86 opcode-description table used by GNU `opcodes` for i386/x86-64. This chunk is a declarative DSL rather than C logic: it defines operand-class aliases, encoding/prefix shorthands, ISA feature gates, and then thousands of instruction templates spanning legacy integer/FPU through MMX/SSE/AVX/AVX-512/APX/AMX-era encodings. The file is clearly build-time input to generated opcode/template data: it includes [`i386-opc.h`] definitions, references “generated templates,” mentions `i386-gen`, and notes assembler-side handling in `gas/config/tc-i386.c`.

Important visible symbols/configuration:
- Front-matter macros normalize the table syntax: operand classes like `Reg8`, `RegXMM`, `RegTMM`; mode gates like `Amd64`, `Intel64`, `x64`; encoding selectors like `Space0F38`, `Vex128`, `EVex512`, `EVexMap4`; operand constraints like `DistinctDest`, `ZU`, `Scc`, `EVexNF`.
- `APX_F(cpuid)` is a notable compatibility macro for instructions that may use VEX for legacy CPUID gating but EVEX for `APX_F`; comments explain assembler-side “massaging” because the generated templates cannot encode the precise boolean requirement directly.
- `C` intentionally reuses the `StaticRounding` bit for commutativity / encoding-lowering hints, which is compact but subtle.
- The file uses parameterized template blocks such as `<alu2>`, `<scc>`, `<incdec>`, `<mul>`, `<sr>`, `<mmx>`, `<sse>`, `<sdh>`, `<Exy>`, `<dq>`, `<bw>`, etc. These expand large instruction families while preserving per-ISA differences in prefixes, operand sizes, masking, broadcasts, and VEX/EVEX forms.
- Visible instruction coverage includes core integer ops (`mov`, `push/pop`, `cmp`, shifts, control transfer), FPU stack ops, prefix pseudo-instructions, MMX/SSE/SSE2/SSE3/SSSE3/SSE4.x, AVX/AVX2/FMA/FMA4/XOP, BMI/BMI2/TBM, AES/PCLMUL/GFNI, AVX-512 subsets, CET/SGX/WAITPKG/ENQCMD/SNP, and AMX tile ops.

Dependencies and integration role:
- Direct dependency on `i386-opc.h` for flag/enum names consumed in the table.
- Indirect integration with opcode-generation tooling (`i386-gen` named in comments) and assembler logic (`gas/config/tc-i386.c` referenced for `int $3` and operand swapping/special handling).
- The table encodes both syntax-dialect behavior (`ATTSyntax`, `IntelSyntax`, `IntelSuffix`) and ISA gating, so it likely feeds both assembly parsing/validation and opcode emission metadata for the binutils x86 stack.

Risks and maintenance concerns visible in this chunk:
- Semantic density is very high: single-line entries combine opcode bytes, CPU predicates, operand forms, and encoding flags; small edits can silently affect instruction matching priority or accepted syntaxes.
- Multiple comments document non-obvious exceptions handled outside the table (`APX_F` gating, `RegKludge`, operand swapping, `ZU` replacement, legacy compatibility forms). These external dependencies make local reasoning incomplete.
- Overloaded flag bits (`C` via `StaticRounding`) and ordering constraints (“must come last,” “must remain after…,” EVEX-to-VEX lowering order sync between `<Vxy>` and `<Exy>`) mean table order is semantically significant.
- AMD vs Intel64 divergences, APX/EVEX backports of older mnemonics, and compatibility aliases increase collision risk between templates.

Study notes:
- Read this as a declarative grammar plus expansion system, not a flat opcode list.
- Start with the macro vocabulary at the top; without that, later entries are hard to decode.
- Then follow one family end-to-end, e.g. `<alu2>` or `<sse>`/`<SSE2Q>`, to see how the DSL expresses legacy, VEX, and EVEX variants.
- Pay attention to comments near special cases; they explain where the table stops and assembler/generator code takes over.
- Because this is only chunk 1 of 2, conclusions should stay limited to visible families and conventions.

### Chunk 2: `chunk-9ab69889500b-00002-of-00002`

## `sources/binutils-gdb/opcodes/i386-opc.tbl`

This chunk is the tail of the x86 opcode definition table, covering recent ISA extensions rather than core legacy instructions. It is declarative data: each row binds a mnemonic to an opcode pattern, required CPU feature gate, encoding flags, and typed operand forms. The visible blocks are organized by extension family: `KEYLOCKER`, `TDX`, `UINTR`, `HRESET`, `AVX512_FP16`, `PREFETCHI`, `CMPCCXADD`, `WRMSRNS`, `MSRLIST`, `RAO_INT`, `LKGS`, `FRED`, `USER_MSR`, `MSR_IMM`, `APX` push/pop pairs, `AVX10_2`, and `MOVRS`.

Important symbols are the feature predicates and encoding attributes. Feature gates such as `AVX512_FP16`, `AVX10_2`, `APX_F(...)`, `USER_MSR`, `MOVRS&x64`, and `TDX&x64` determine when an instruction is legal. Encoding/configuration flags such as `Modrm`, `RegMem`, `Load`, `Masking`, `Src1VVVV`, `DstVVVV`, `Map5`, `Map6`, `Map7`, `Space0F38`, `Space0F3A`, `EVex128/256/512`, `EVexLIG`, `VexW0/W1/WIG`, `Broadcast`, `Disp8ShiftVL`, `Disp8MemShift=*`, `StaticRounding`, `SAE`, `DistinctDest`, `NoSuf`, and syntax selectors like `ATTSyntax` / `IntelSyntax` drive encoding and printer/parser behavior. Operand classes like `RegXMM|RegYMM|RegZMM`, `RegMask`, `Imm8`, `Imm32`, `Unspecified|BaseIndex`, and mixed scalar/vector memory forms encode both type and addressing constraints.

The chunk also shows the table language’s macro system for instruction families. Templates such as `vcmp<frel>ph`, `cmp<cc>xadd`, `a<rao>`, `vcvtbiasph2<cvt8>`, `v<fm><fma>bf16`, `vcvtbf162i<sign>bs`, `vminmaxp<sdh>`, and `vcomxs<sdh>` expand whole opcode families from compact parameter sets. That makes this file depend heavily on parser/generator logic elsewhere in the opcodes backend that understands placeholder syntax, feature expressions, operand unions, and EVEX/APX-specific flags.

Integration-wise, this table is the authoritative source for assembler/disassembler support for these instructions. The comments reveal some backend coupling: for example, `uwrmsr` immediate forms note that `md_assemble()` swaps operands, and paired AT&T/Intel entries for `vcvtsi2sh` / `vcvtusi2sh` exist because syntax handling differs. Duplicated mnemonics with different vector lengths or EVEX widths (`vcvtph2dq`, `vcvthf82ph`, `vcvttph2qq`, etc.) indicate the generator must resolve overloads by operand typing plus feature/width constraints.

Main risks in this chunk are consistency and ambiguity. Many instructions are overloaded across widths, maps, and syntax modes; a wrong `Disp8MemShift`, `VexW*`, feature gate, or operand union can silently misencode or mis-disassemble. APX and EVEX additions increase collision risk with legacy mnemonics (`urdmsr`, `vmovw`, `movrs`). Templated families compress repetition but make local review harder, because one parameter bug fans out across many emitted instructions. Study this chunk by extension block and by repeated flag patterns rather than linearly; the `AVX512_FP16` and `AVX10_2` sections are especially dense and show the dominant encoding idioms used by the modern vector ISA support.
