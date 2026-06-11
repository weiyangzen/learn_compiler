## `sources/binutils-gdb/opcodes/ia64-asmtab.h`
Purpose: declares the compact table formats consumed by IA-64 opcode lookup/assembly/disassembly code after `ia64-gen` shrinks the source opcode tables.

Important symbols/configuration:
- `struct ia64_main_table`: compact base opcode record: string-table index, opcode type, outputs, base bits/mask, up to 5 operand IDs, flags, and root completer index.
- `struct ia64_completer_table`: DAG node for mnemonic suffixes/completers, including bit patch (`bits`, `mask`, `offset`), alternate/subentry links, terminal marker, and dependency index.
- `struct ia64_dis_names`: reverse-mapping entry for disassembly; `completer_index` is a bit-encoded walk through the completer DAG, `insn_index` selects `main_table`, `next_flag` chains alternate decodes, `priority` orders them.

Dependencies:
- `opcode/ia64.h` for `ia64_insn` and opcode/operand enum compatibility.

Integration role:
- This is the schema contract between generated tables and consumers. Comments document the core rule that only terminal completers contribute dependencies, which matters for hazard/resource analysis.

Risks:
- Bitfields (`offset`, `terminal_completer`, `insn_index`, `next_flag`) rely on compiler C layout within the build, so the tables are source-level ABI, not a portable serialized format.
- `operands[5]` hard-codes operand-count limits.

Study notes:
- The completer DAG is central: one base opcode plus suffix paths like `cmp.lt.unc`.
- `completer_index` in `ia64_dis_names` is not a flat ID; it is a traversal encoding.

## `sources/binutils-gdb/opcodes/ia64-dis.c`
Purpose: runtime IA-64 disassembler entrypoint for GNU opcodes.

Important symbols/configuration:
- `unit_to_type()`: maps template execution unit plus opcode bits to `enum ia64_insn_type`; special-cases some I/M units as A-type when `IA64_OP(opcode) >= 8`.
- `print_insn_ia64()`: reads a 16-byte bundle, extracts template/slots, selects the relevant slot by address offset, decodes opcode, and prints mnemonic/operands.
- Special operand reconstruction is inlined for `IA64_OPND_IMMU64`, `IA64_OPND_IMMU62`, and `IA64_OPND_TGT64`.
- Pretty-printers rename many AR/CR register numbers to architectural aliases (`ar.pfs`, `cr.ipsr`, etc.).

Dependencies:
- `disassemble.h`, `opcode/ia64.h`, BFD byte helpers, `ia64_templ_desc`, `elf64_ia64_operands`, `ia64_dis_opcode()`, `ia64_free_opcode()`.

Integration role:
- This is the consumer of the generated decode tables and operand descriptors. It turns bundle bits into the final textual assembly syntax, including predicates and stop markers `;;`.

Risks:
- Bundle decode is manually bit-sliced; any table/schema drift breaks disassembly silently into `data8`.
- `slotnum` adjustment for MLI template (`template_val == 2`) is subtle and affects return stride.
- Register alias maps are duplicated logic; architectural updates would require manual maintenance here.

Study notes:
- IA-64 bundles are always read little-endian regardless of target display endianness.
- Predicates are suppressed either by `IA64_OPCODE_NO_PRED` or when predicate register field is zero.
- Failure path prints raw `data8` rather than partial mnemonic output.

## `sources/binutils-gdb/opcodes/ia64-gen.c`
Purpose: generator that compacts maintainable IA-64 opcode/dependency sources into dense tables for the assembler/disassembler and dependency checker.

Important symbols/configuration:
- Core structures:
  - `main_entry`: unique base opcode keyed by name prefix + structural opcode identity.
  - `completer_entry`: DAG node for mnemonic suffixes and per-terminal dependency binding.
  - `disent` / `bittree`: intermediate reverse-decode state machine.
  - `rdep`, `iclass`, `opdep`, `deplist`: resource dependency model.
- Input loaders:
  - `load_insn_classes()` parses `ia64-ic.tbl`.
  - `load_depfile()` / `load_dependencies()` parse `ia64-raw.tbl`, `ia64-waw.tbl`, `ia64-war.tbl`.
- Matching logic:
  - `in_iclass()` is the critical classifier from concrete opcode rows to abstract instruction classes, with many hand-coded exceptions for `mov`, `br`, `probe`, `lfetch`, `cmp`, etc.
  - `insert_opcode_dependencies()` resolves resource hazards for each terminal opcode/completer combination.
- Table generation:
  - `collapse_redundant_completers()` canonicalizes shared completer DAGs.
  - `generate_disassembler()` builds and compacts a bit-driven decode automaton.
  - `print_*` functions emit C source for strings, dependencies, completers, main table, and disassembly tables.

Dependencies:
- Source opcode tables: `ia64-opc-*.c`.
- Instruction class/dependency text files: `ia64-ic.tbl`, `ia64-raw.tbl`, `ia64-waw.tbl`, `ia64-war.tbl`.
- `ia64-opc.h`, `libiberty`, `safe-ctype`, `getopt`, `libintl`.

Integration role:
- This is the bridge from editable declarative opcode lists into the compact runtime data structures declared in `ia64-asmtab.h` and used by opcode lookup/disassembly.

Risks:
- Large amounts of semantic knowledge are encoded as string tests in `in_iclass()` and specifier parsing; correctness depends on mnemonic naming conventions staying stable.
- `insert_deplist()` uses a fixed `char set[0x10000]`; dependency IDs are assumed to fit `unsigned short`.
- Some logic aborts on unexpected forms instead of recovering, appropriate for a generator but brittle to input evolution.
- Dynamic opcodes (`IA64_TYPE_DYN`) are excluded from the disassembler tree, so omissions there are intentional.

Study notes:
- The generator deduplicates at multiple levels: strings, dependency lists, completer subtrees, and decode subtrees.
- Pseudo-ops are preserved as opcode rows and influence aliasing/priority.
- `completer_index` is reversed before storage in `add_dis_table_ent()`, matching the walk format described in `ia64-asmtab.h`.

## `sources/binutils-gdb/opcodes/ia64-ic.tbl`
Purpose: declarative instruction-class taxonomy used to map concrete opcodes onto dependency/resource classes.

Important symbols/configuration:
- Format is `Class; Events/Instructions`.
- Classes can include:
  - other classes via `IC:...`
  - concrete mnemonics
  - comments/filters in brackets, e.g. `fcmp[Field(sf)==s0]`
  - format restrictions, e.g. `br.call[Format in {B5}]`
  - exclusion/composite syntax via backslash, interpreted by `fetch_insn_class()`
  - note annotations like `+11`, `+15`, `+16`.
- Coverage spans broad groups (`gr-readers`, `pr-writers`, `priv-ops`) and fine-grained subcases (specific AR/CR register movements, branch forms, speculative loads, predicate writer families).

Dependencies:
- Consumed by `ia64-gen.c`; names must align with opcode mnemonics and the generator’s special-case parser.

Integration role:
- This table is the policy layer for dependency assignment. It lets the generator avoid embedding all hazard information directly in every opcode row.

Risks:
- Matching is string-driven and tightly coupled to generator heuristics like `Field(...)` and `Format in {...}` parsing.
- The table is dense and overlapping; small naming changes can silently remap dependencies.
- Sentinel classes like `none`, `ReservedBQP`, `ReservedQP` have special semantic meaning in the generator.

Study notes:
- Many `mov-*` classes exist solely to disambiguate register-file/control-register resource usage.
- Predicate note `+11` is treated specially by generator code.
- This file is a major source of behavioral meaning despite not containing executable code.

## `sources/binutils-gdb/opcodes/ia64-opc-a.c`
Purpose: source opcode table for IA-64 A-unit instructions.

Important symbols/configuration:
- Local macros define bitfield encoders/masks (`bImm14`, `bR3a`, `bX2a`, `bX4`, etc.) and composite opcode constructors (`OpX2aVeX4X2b`, `OpX2TbTaC`, `OpX2TaC`).
- `ia64_opcodes_a[]` enumerates arithmetic, compare, packed-SIMD, and immediate forms.
- `A` and `A2` set type/output-count pairs; `A2` rows mainly model dual-predicate compare instructions.
- Many rows are explicit pseudos using operand swapping or alternate names, especially `cmp*` families and `mov` aliases for `adds`/`addl`.

Dependencies:
- `ia64-opc.h` for `struct ia64_opcode`, operand IDs, flag macros like `PSEUDO`.

Integration role:
- Feeds `ia64-gen` as the canonical editable description of A-type encodings and aliases.

Risks:
- Compare families are highly repetitive; pseudo/non-pseudo distinctions depend on operand ordering and flags rather than separate decoder logic.
- Macro-generated masks obscure exact bit layouts during review.
- Comment notes that one `mov` immediate pseudo was deliberately removed because relocatable immediates broke it.

Study notes:
- Rows sharing the same encoding but different operand ordering are how assembler-friendly pseudo mnemonics are represented.
- Packed ops (`padd*`, `psub*`, `pcmp*`) encode suffix semantics directly in mnemonic names before generator compaction.

## `sources/binutils-gdb/opcodes/ia64-opc-b.c`
Purpose: source opcode table for IA-64 B-unit branch/control-flow instructions.

Important symbols/configuration:
- Bitfield macros cover branch-type and hint/control fields (`bBtype`, `bPa`, `bWha`, `bWhc`, `bPr`, `bX6`).
- Composite macros generate large branch families for direct/indirect branches, calls, returns, loop branches, and branch prediction hints.
- `B0` vs `B` distinguish output counts/types; some rows are slot-restricted or modify rotating register state via flags like `MOD_RRBS`, `SLOT2`, `LAST`, `PRIV`, `NO_PRED`.

Dependencies:
- `ia64-opc.h` for operand/flag definitions such as `TGT25c`, `B1`, `B2`, `TAG13`, `PSEUDO`.

Integration role:
- Encodes the branch-space explosion in a maintainable macro-heavy form; generator later deduplicates common prefixes/completers.

Risks:
- Heavy macro reuse can hide that many mnemonics share identical encodings and differ only by pseudo status.
- Control-flow flags (`MOD_RRBS`, `LAST`, `NO_PRED`) materially affect scheduling/semantic interpretation and are easy to miss in reviews.
- Direct and indirect branch families coexist with similar names; class/dependency mapping must distinguish them correctly.

Study notes:
- IA-64 branch mnemonics encode branch prediction and “few/many/clr” completers as part of the name.
- `brp*` rows are prediction instructions, not branches themselves, and carry `TAG13`-style operands.

## `sources/binutils-gdb/opcodes/ia64-opc-d.c`
Purpose: small table of `IA64_TYPE_DYN` opcode patterns used for dynamically resolved/ambiguous instruction families.

Important symbols/configuration:
- `ia64_opcodes_d[]` contains minimal rows for `add`, `break`, `chk.s`, `hint`, `mov`, and `nop`.
- All rows have zero opcode/mask fields and rely on type `IA64_TYPE_DYN` plus operand signatures.

Dependencies:
- Implicitly depends on `struct ia64_opcode` and operand enums already visible in surrounding build context.

Integration role:
- `ia64-gen` ingests these rows for naming/dependency purposes but explicitly excludes `IA64_TYPE_DYN` from reverse disassembler table generation.

Risks:
- Because opcode bits are zeroed, these rows are not normal encodings; misuse outside the intended dynamic-resolution path would be wrong.
- The file lacks its own include in the shown snippet, so it relies on inclusion context from `ia64-gen.c`.

Study notes:
- This is a metadata table more than an encoding table.
- Useful to remember when tracing why some mnemonics exist in dependency logic but not as direct decode leaves.

## `sources/binutils-gdb/opcodes/ia64-opc-f.c`
Purpose: source opcode table for IA-64 floating-point/unit-F instructions.

Important symbols/configuration:
- Macro layer defines FP-specific bitfields (`bF2`, `bF4`, `bSf`, `bQ`, `bTa`, etc.) and constructors for scalar/paired/compare forms.
- `ia64_opcodes_f[]` covers reciprocal/sqrt assist, min/max, boolean FP ops, conversions, FP compares, fused multiply-add/subtract families, extended multiply/add (`xmpy`, `xma`), and predicate-producing FP tests.
- Extensive pseudo-op coverage maps default `.s0` or operand-reversed variants to friendlier mnemonics.
- Flags like `F2_EQ_F3` encode operand-equality constraints for some pseudo forms.

Dependencies:
- `ia64-opc.h` for opcode definitions, operand IDs, and pseudo flags.

Integration role:
- Canonical source for a very large FP mnemonic space that the generator later compresses into base opcodes + completers.

Risks:
- Many apparent duplicates are intentional pseudo aliases; removing them would change assembler/disassembler behavior.
- Commented collisions matter: `fnorm` and `fcvt.xuf` intentionally share encodings.
- Operand order is semantically important for pseudo comparisons like `fpcmp.gt` vs base `fpcmp.lt`.

Study notes:
- Suffix `.s0`..`.s3` is pervasive and later becomes a classic completer case.
- Predicate-generating FP compares mirror the A/I integer compare style: base encodings plus pseudo aliases by swapping predicate outputs or FP operands.

## `sources/binutils-gdb/opcodes/ia64-opc-i.c`
Purpose: source opcode table for IA-64 I-unit instructions.

Important symbols/configuration:
- Macro set defines a wide variety of bitfield constructors for integer/extract/test/permute forms (`bX3`, `bX6`, `bZa`, `bZb`, etc.).
- `ia64_opcodes_i[]` includes control-like ops (`break.i`, `nop.i`, `chk.s.i`), multiple `mov` forms, zero/sign extension, deposit/extract/shift families, predicate test instructions (`tf*`, `tbit*`, `tnat*`), and multimedia/permutation ops (`mix*`, `pack*`, `unpack*`, `pmpy*`, `mux*`, `pshr*`, `pshl*`, `popcnt`, `clz`).
- `FULL17` is a mask helper used to define a pseudo `mov` variant with a deliberately duplicated constant expression.

Dependencies:
- `ia64-opc.h` for operand IDs and flags such as `PSEUDO`, `LEN_EQ_64MCNT`, `X_IN_MLX`.

Integration role:
- Supplies the dense I-unit source descriptions that later drive both mnemonic compaction and dependency classification.

Risks:
- The comment “Don’t remove one of the seemingly redundant `FULL17`-s” signals non-obvious encoding requirements; cleanup here can break matching.
- Many `mov` forms are overloaded across branch, predicate, IP, AR, and immediate movement; class matching in `ia64-gen.c` depends on these exact operand shapes.
- Test instruction families are encoded with paired predicate outputs and lots of pseudo inversions, so operand-order mistakes are easy.

Study notes:
- This file shows how IA-64 uses mnemonic families plus completers instead of separate opcodes for many predicate/test operations.
- The packed integer/media instructions here complement the A-unit SIMD-like forms rather than replacing them.
