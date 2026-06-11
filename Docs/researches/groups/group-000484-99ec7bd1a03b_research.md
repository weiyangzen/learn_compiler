## `sources/binutils-gdb/include/opcode/arc.h`
- Purpose: central ARC opcode metadata API for GAS/GDB/binutils. It defines instruction classes, operand/flag schemas, pseudo-instruction mappings, AUX registers, relax opcodes, and encoding helper macros.
- Important symbols: `struct arc_opcode`, `struct arc_operand`, `struct arc_flag_operand`, `struct arc_pseudo_insn`, `struct arc_aux_reg`; CPU masks like `ARC_OPCODE_ARC600`/`ARC_OPCODE_ARCV2`; operand flags like `ARC_OPERAND_LIMM`, `ARC_OPERAND_PCREL`; encoding macros like `INSN3OP_*`, `MINSN3OP_*`.
- Dependencies/configuration: uses `bool` and `size_t` but does not include their headers here, so inclusion order matters. Many `extern` tables (`arc_opcodes`, `arc_operands`, flag arrays, pseudo tables) are defined elsewhere and this header is purely schema plus constants.
- Integration role: shared contract between assembler/disassembler and debugger. The `insert`/`extract` function pointers make operand behavior table-driven, while pseudo-insn and relocation-equivalence tables let assembly syntax diverge from raw encodings without changing core decode logic.
- Risks: heavy macro surface makes correctness sensitive to local naming and context. `ARC_OPERAND_IS_FAKE(op)` actually references `operand->flags`, so it assumes a local variable named `operand`; that is brittle. Large bitmask enums/subclass flags also invite accidental overlap or stale feature gating if external tables drift.
- Study notes: read this with the ARC opcode-table implementation beside it; the header alone gives the data model, not concrete operand indices or flag codes. The `arg_32bit_*` and `flags_*` extern arrays are effectively reusable operand/flag templates for extension instruction definitions.

## `sources/binutils-gdb/include/opcode/arm.h`
- Purpose: canonical ARM feature-bit vocabulary for assembler/disassembler support, covering ISA generations, extension sets, coprocessor/FPU capabilities, and composed architecture profiles.
- Important symbols: base bits `ARM_EXT_*`, `ARM_EXT2_*`, `ARM_EXT3_*`; composite architecture macros `ARM_AEXT_*`, `ARM_ARCH_*`; FPU feature bundles `FPU_VFP_*`, `FPU_ARCH_*`; `arm_feature_set` plus helpers such as `ARM_CPU_HAS_FEATURE`, `ARM_FSET_CPU_SUBSET`, `ARM_MERGE_FEATURE_SETS`.
- Dependencies/configuration: this is a macro-heavy header with no includes; it is intended to be consumed by other ARM opcode/feature tables. Features are split across `core[3]` and `coproc` because one word was insufficient.
- Integration role: the rest of the ARM opcode machinery can test one normalized `arm_feature_set` instead of hardcoding ISA/version logic everywhere. It also encodes compatibility relationships, e.g. v8/v9 or VFP/Neon bundles.
- Risks: correctness depends on keeping composite macros internally consistent; many are intersections/unions with explicit masks, so a wrong bit quietly changes availability. `ARM_ARCH_UNKNOWN`/`ARM_ANY` intentionally exclude MVE bits, which is subtle and easy to misread as “all features”.
- Study notes: the useful mental model is “primitive bits first, composed architectures second, runtime tests last.” If debugging why an instruction is accepted or rejected, expand the relevant `ARM_ARCH_*` macro and inspect the resulting `arm_feature_set`.

## `sources/binutils-gdb/include/opcode/avr.h`
- Purpose: AVR ISA capability flags plus a declarative instruction list driven by `AVR_INSN(...)` macro expansions supplied elsewhere.
- Important symbols: feature masks `AVR_ISA_*` and aggregate families like `AVR_ISA_AVR5`, helper predicates `REGISTER_P`, `AVR_UNDEF_P`, `AVR_SKIP_P`, `AVR_DISP0_P`, operand constraint legend in comments, and the long instruction table entries for core/pseudo mnemonics.
- Dependencies/configuration: this file expects `AVR_INSN` and likely `struct` definitions to be provided by the includer; it is a table source, not a standalone API header. Comments document operand letters and disassembly ordering rules.
- Integration role: one source of truth for mnemonic spelling, operand syntax, opcode bit patterns, word size, and ISA gating. Alias/pseudo behavior is represented by duplicate encodings (`clr`, `lsl`, `rol`, `tst`, `bclr`, `bset`, etc.) ordered so disassembly prefers one spelling.
- Risks: ordering is semantically important; changing entry order can change disassembly output. Some instructions share encodings and rely on operand constraints or “next entry” comments for correct interpretation. The `?` operand and hidden `__gcc_isr` pseudo are especially context-sensitive.
- Study notes: treat the binary pattern strings as the real encoding spec. The comments around undefined opcodes, skip instructions, and `b+0` load/store special-casing explain several decoder edge cases that are not obvious from the macro calls alone.

## `sources/binutils-gdb/include/opcode/bfin.h`
- Purpose: bitfield layout definitions for Blackfin instruction formats, especially DSP32, load/store, branch, pseudo-debug, and control encodings.
- Important symbols: small semantic helpers `is_macmod_pmove`, `is_macmod_hmove`, `is_macmod_signed`; many format structs such as `DSP32Mac`, `DSP32Alu`, `LDST`, `BRCC`, `LoopSetup`; per-field `*_bits`/`*_mask` constants; `init_*` aggregate initializers.
- Dependencies/configuration: self-contained except standard C. It does not define opcode tables; instead it standardizes format descriptions used elsewhere for encode/decode.
- Integration role: consumers can describe instructions by plugging these format templates into parsers/disassemblers instead of open-coding shifts and masks. The mirrored struct definitions and `init_*` macros suggest table-driven generation or verification code.
- Risks: many nearly identical structs/macros mean copy/paste drift is a real hazard. There are naming inconsistencies such as `bits_p` vs `bits_P`, singular `bit` in some `LDSTii_*` definitions, and overlapping semantic fields whose distinction is only documented by ASCII art. Using the wrong initializer would silently misdecode.
- Study notes: the ASCII bit diagrams are the key documentation here. Read them first, then map them to `*_bits` and `*_mask`. The header is effectively a compact machine-readable ISA field map.

## `sources/binutils-gdb/include/opcode/bpf.h`
- Purpose: shared BPF ISA description for binutils, including endian handling, instruction field masks, opcode-class constants, instruction IDs, printable syntax templates, and extractor/matcher APIs.
- Important symbols: `enum bpf_endian`, `bpf_insn_word`, ISA versions `BPF_V1`..`BPF_XBPF`, field masks `BPF_CODE`/`BPF_DST`/`BPF_IMM32`, opcode fragments `BPF_CODE_*`, `BPF_CLASS_*`, `BPF_MODE_*`, `enum bpf_insn_id`, `struct bpf_opcode`, and APIs like `bpf_match_insn`, `bpf_extract_*`.
- Dependencies/configuration: includes `<stdint.h>`. Constants are defined assuming big-endian word layout, and helper code is responsible for handling actual little/big-endian instruction groups.
- Integration role: provides both semantic identity (`bpf_insn_id`) and textual assembly templates (`normal`, `pseudoc`) for each instruction. The template language is central to parsing/printing and includes register-width-aware placeholders and explicit signed-offset rules.
- Risks: endianness is easy to mishandle because the constants are always expressed in big-endian form even when matching little-endian instructions. `lddw` being 128-bit is another special case that affects table matching and immediate extraction.
- Study notes: the most useful split is “encoding constants” vs “table schema.” The comments on `%o16`, `%I32`, and repeated register placeholders explain parsing behavior that would otherwise be easy to misimplement.

## `sources/binutils-gdb/include/opcode/cgen.h`
- Purpose: generic infrastructure for CGEN-generated assemblers/disassemblers: attributes, ISA/machine descriptions, operands, fields, syntax encoding, instruction tables, keyword tables, handler dispatch, and CPU descriptor lifecycle.
- Important symbols: `CGEN_CPU_DESC`, `CGEN_ATTR` and attribute macros, `CGEN_ISA`, `CGEN_MACH`, `CGEN_FIELDS`, `CGEN_EXTRACT_INFO`, parse/insert/extract/print handler typedefs, `CGEN_OPERAND`, `CGEN_IFLD`, `CGEN_OPCODE`, `CGEN_IBASE`, `struct cgen_insn`, `CGEN_CPU_TABLE`, and APIs like `CGEN_SYM(cpu_open)`, `CGEN_SYM(init_asm)`, `cgen_lookup_insn`.
- Dependencies/configuration: includes `symcat.h`, `cgen/bitset.h`, and `<stdint.h>`. Many interfaces are conditional on `__BFD_H_SEEN__`, so `bfd_vma`-using signatures only appear when `bfd.h` was included first.
- Integration role: this is the abstraction layer that lets many targets share one assembler/disassembler framework while machine-specific `*-desc.h` files plug in tables and handlers. Hash tables, keyword lookup, operand parsing callbacks, and runtime-added entries all live here.
- Risks: the header is extremely stateful and macro-driven. Inclusion order around `bfd.h` changes available prototypes. Many structs contain variable-sized trailing attribute storage, so entry sizing must stay consistent with generated tables. Architecture-specific enums must align with generated data.
- Study notes: separate static description concepts from runtime state. Static: ISA, mach, operands, ifields, instructions. Runtime: `CGEN_CPU_TABLE`, hash tables, selected ISAs/machs, parser callbacks. The `CGEN_SYM` macro is the bridge between generic code and per-architecture generated symbol names.

## `sources/binutils-gdb/include/opcode/convex.h`
- Purpose: data tables for Convex instruction disassembly, mapping encoded forms to mnemonic/opcode fragments, operand forms, and register-name strings.
- Important symbols: operand/form constants like `rrr`, `a3`, `pcrel`; register-class constants like `V`, `S`, `PSW`, `PC`; register-name array `op[]`; large `format*`/`e0_format*`/`e1_format*` tables of `struct formstr`; mnemonic fragment tables `lop[]` and `rop[]`.
- Dependencies/configuration: this file is not standalone in the provided view. It relies on `struct formstr` being defined elsewhere. It also defines actual global arrays directly in the header, which implies it is intended for single translation-unit inclusion or older-style inclusion patterns.
- Integration role: likely a decoder lookup source where an instruction format selects one of these tables, then a `formstr` entry combines a base mnemonic index (`lop`), suffix index (`rop`), operand pattern, and register classes to produce disassembly.
- Risks: because full type definitions are absent here, consumers depend on external agreement about `struct formstr` layout. Defining non-`static` arrays in a header is fragile for modern multi-TU builds. Many zero-filled slots appear reserved/unused; index integrity is critical.
- Study notes: do not try to infer missing struct layout beyond visible initializer shape. The clearest facts available are that the tables are indexed decode maps and `lop`/`rop` provide mnemonic base/suffix string composition.

## `sources/binutils-gdb/include/opcode/cr16.h`
- Purpose: CR16 operand/register/instruction metadata used by assembler, disassembler, and debugger.
- Important symbols: register enums `reg`/`preg`, argument enum `argtype`, operand enum `operand_type`, instruction-attribute flags like `ARITH_INS`, `REG_LIST`, `REVERSE_MATCH`, `RELAXABLE`, operand flags like `OP_UNSIGNED`, `OP_SHIFT_DEC`, data structs `operand_desc`, `inst`, `argument`, `ins`, `operand_entry`, `reg_entry`.
- Dependencies/configuration: mostly self-contained, but assembler-only fields in `ins` are gated on `TC_CR16` and require `expressionS` and `bfd_reloc_code_real_type`. External opcode/register/trap/condition tables are declared, not defined.
- Integration role: the `inst` table schema ties mnemonic, size, fixed match bits, attributes, and operand descriptors together. Separate operand and register tables let the backend validate ranges, register classes, and special syntax like register pairs or processor registers.
- Risks: several enums deliberately alias values (`r12_L` and `r12`, `era` and `r14`, `dcr` and `dcrl`), which is convenient but can confuse code that assumes uniqueness. Attribute bits mix instruction kind and orthogonal flags in one field, so masking via `CR16_INS_MASK` is essential.
- Study notes: start with the operand taxonomy. Much of CR16 assembly behavior is driven by distinguishing immediate/displacement/register-base shapes, not just mnemonic names. The comments explicitly say enum order is ABI-like because tables index by enum value.

## `sources/binutils-gdb/include/opcode/cris.h`
- Purpose: CRIS opcode/register metadata plus CPU-version gating and decoder-specific constants for prefixes, branches, jumps, and special registers.
- Important symbols: `enum cris_insn_version_usage`, `struct cris_spec_reg`, `struct cris_support_reg`, `struct cris_cond15`, prefix/opcode constants like `BDAP_*`, `DIP_*`, `JUMP_*`, condition codes `CC_*`, `enum cris_imm_oprnd_size_type`, `enum cris_op_type`, and `struct cris_opcode`.
- Dependencies/configuration: self-contained aside from external tables (`cris_spec_regs`, `cris_opcodes`, `cris_cc_strings`, etc.). Uses a compatibility `const` fallback for non-ANSI environments.
- Integration role: gives both syntactic decode info (`match`, `lose`, `args`) and semantic classification (`cris_op_type`) for GDB/GAS/binutils. Version applicability is first-class for both instructions and special registers, so decoding/assembly can warn or reject based on CPU generation.
- Risks: the version enum includes several nuanced ranges (`v3p`, `v3_10`, `v10p`, `v32p`) and a warning-only state; backends must interpret them consistently. Some opcode constants encode legacy/compatibility quirks, especially around jump opcodes and NOP forms across v32/non-v32.
- Study notes: the header mixes three layers: architectural naming tables, raw opcode constants, and high-level opcode-table schema. The `args` field format is not explained here, so full operand parsing behavior must be studied in the implementation file.

## `sources/binutils-gdb/include/opcode/crx.h`
- Purpose: CRX analogue of the CR16 metadata layer, covering general/user/coprocessor registers, operand types, instruction attributes, and opcode-table schema.
- Important symbols: register enums `reg` and `copreg`, argument enum `argtype`, operand enum `operand_type`, instruction-type and formatting flags (`ARITH_INS`, `COP_BRANCH_INS`, `REVERSE_MATCH`, `DISPUB4`, `CST4MAP`, `RELAXABLE`), and structs `operand_desc`, `inst`, `argument`, `ins`, `operand_entry`, `reg_entry`.
- Dependencies/configuration: assembler-only members in `ins` depend on `TC_CRX`. Most concrete tables are external (`crx_instruction`, `crx_regtab`, `crx_copregtab`, `crx_cst4_map`, etc.).
- Integration role: unifies mnemonic matching, operand placement, addressing-mode validation, and special CRX features like coprocessor registers and mapped 4-bit constants. The flags show the backend has to handle multiple encoding templates and displacement maps.
- Risks: attribute bits combine instruction classes and encoding quirks, so misuse of `CRX_INS_TYPE` vs raw flag checks can cause logic bugs. `regr` vs `regr8`, multiple displacement families, and `OP_UPPER_64KB` imply address-size rules that are easy to mishandle if only mnemonic is considered.
- Study notes: compared with CR16, CRX adds more architectural modes: user regs, coprocessor regs, constant mapping, and displacement-map variants. That is the main conceptual difference to track when reading table implementations.

## `sources/binutils-gdb/include/opcode/csky.h`
- Purpose: feature-bit definitions and arch/ABI helpers for C-SKY assembler/disassembler support, plus the public disassembler entrypoint.
- Important symbols: ISA bits `CSKYV1_ISA_*`, `CSKYV2_ISA_*`, feature bits like `CSKY_ISA_TRUST`, `CSKY_ISA_MAC_DSP`, float/VDSP bits, architecture/ABI encodings `CSKY_ABI_V1`, `CSKY_ARCH_803`, helper predicates `IS_CSKY_V1`, `IS_CSKY_ARCH_810`, and `print_insn_csky`.
- Dependencies/configuration: includes `dis-asm.h` because it exposes `print_insn_csky(bfd_vma, struct disassemble_info *)`. Feature masks use `uint64_t` but this header does not include `<stdint.h>` here, so another header must provide it before inclusion.
- Integration role: one compact place to classify CPUs/ABIs and optional extensions so the decoder/assembler can gate instructions and interpret ELF flags consistently.
- Risks: ABI bits, arch ID bits, and capability flags all share the same integer space but mean different things. Callers must mask correctly with `CSKY_ARCH_MASK`/`CSKY_ABI_MASK`. Lack of local `<stdint.h>` include is an inclusion-order hazard.
- Study notes: the header is intentionally thin. The main thing to extract is the encoding of “architecture identity” versus “feature capability,” because both will likely appear in opcode-table predicates elsewhere.

## `sources/binutils-gdb/include/opcode/d10v.h`
- Purpose: D10V opcode-table and operand-table schema plus execution/packing metadata used by assembler/disassembler/optimizer.
- Important symbols: instruction format constants `FM00`..`FM11`, `struct d10v_opcode`, opcode-shape tags `SHORT_2`, `LONG_B`, `OPCODE_FAKE`, unit tags `IU`/`MU`, execution flags like `PARONLY`, `SEQ`, `BRANCH_LINK`, operand schema `struct d10v_operand`, operand flags such as `OPERAND_DEST`, `OPERAND_ADDR`, `OPERAND_ATMINUS`, and predefined register table `struct pd_reg`.
- Dependencies/configuration: self-contained and uses external tables `d10v_opcodes`, `d10v_operands`, `d10v_predefined_registers`. C++ guards are present.
- Integration role: unlike simpler opcode tables, this one carries scheduling/parallelism information (`unit`, `exec_type`, memory/flag side effects) in addition to encoding. That supports not just parsing/disassembly but D10V-specific packing/optimization rules.
- Risks: semantic flags are dense and overlapping; a table bug can affect execution pairing rules, not just pretty-printing. Fake placeholder opcodes are followed by concrete variants, so opcode-table order matters. Some operand flags are validation-only (`OPERAND_NOSP`) rather than hard match constraints.
- Study notes: read this as both ISA metadata and microarchitecture metadata. The distinction between encoding form (`SHORT_*`, `LONG_*`) and execution constraints (`PAR`, `ALONE`, `RF0`, `WCAR`) is important for understanding why the opcode table is richer than a normal disassembler table.
