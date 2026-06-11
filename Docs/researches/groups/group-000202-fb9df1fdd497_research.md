## `sources/binutils-gdb/gas/config/tc-tic54x.c`
Purpose: GAS backend for TI TMS320C54x, covering target-specific pseudo-ops, macro/substitution behavior, section/layout semantics, instruction parsing/encoding, relocation emission, and late frag relaxation for bit/word-oriented directives.

Important symbols/configuration:
- `tic54x_insn` is the central per-instruction assembly state: template pointer, parsed operands, parallel-op state, lk-addressing flags, word count, and up to 3 encoded opcode words with relocation metadata.
- Target mode state is global: `amode` (`c_mode`/`far_mode`), `cpu` (`V541`..`V546LP`), `assembly_begun`, `emitting_long`, plus deferred-init flags `cpu_needs_set` and `address_mode_needs_set`.
- Structure/union support is implemented via `struct stag` and `stag_hash`; nested `.struct/.union` blocks track fields, sizes, bitfield offsets, and synthetic symbols for field dereference paths.
- Macro substitution is nontrivial: `subsym_hash[]`, `local_label_hash[]`, `subsym_recurse_hash`, `macro_level`, `subsym_ent_t`, and `subsym_procs[]` implement TI-style substitution symbols, built-in string/math functions, and macro-local labels.
- `md_pseudo_table[]` is the backend’s directive surface. It wires TI-specific directives like `.asg`, `.eval`, `.usect`, `.tag`, `.mmregs`, `.mlib`, `.space/.bes`, `.field`, `.version`, `.c_mode/.far_mode`, `.loop/.break`, and listing controls.

Dependencies:
- Core GAS internals: `as.h`, `macro.h`, `subsegs.h`, frag/fixup APIs, symbol APIs, expression parsing, listing controls, and include handling.
- BFD/COFF integration: `obj-coff.h`, section flags like `SEC_TIC54X_BLOCK`/`SEC_TIC54X_CLINK`, relocation codes such as `BFD_RELOC_TIC54X_23`, and `tc_gen_reloc`.
- Opcode/target tables from `opcode/tic54x.h`: instruction templates, registers, condition codes, status bits, misc symbols.
- `math.h` is used directly for built-in substitution math functions.

Integration role:
- `md_begin`, `md_assemble`, `md_apply_fix`, `tc_gen_reloc`, `tic54x_relax_frag`, and `tic54x_convert_frag` are the core assembler backend hooks.
- Line preprocessing is customized through `tic54x_start_line_hook`, enabling TI substitution semantics and multi-line parallel instruction handling before normal parsing.
- Instruction flow is split into parse/match/encode/emit stages: `get_operands` -> `tic54x_parse_insn` / parallel variants -> `encode_operand` family -> `emit_insn`.
- Section/data directives integrate with GAS frag machinery while preserving TI-specific word/bit semantics, including partial-word allocation and special longword endianness handling.

Risks:
- The file itself documents compatibility gaps with TI tools, especially relocatable handling of `ld #_label, dp`, string behavior, and some struct/subsymbol details.
- Global mutable state is extensive; mode changes after assembly starts are rejected in some places but many behaviors depend on ordering.
- `tic54x_mlib` uses `tmpnam`, temporary files, and archive member extraction via BFD; that is fragile and historically unsafe.
- `subsym_substitute` is complex and stateful, mixing recursive substitution, forced substitution syntax, function evaluation, local-label rewriting, and conditional `=` rewriting; this is a high-regression area.
- Bitfield/`.space/.bes` handling spans immediate emission and relax-time patching. The `frag->tc_frag_data` protocol is subtle and easy to break if nearby code changes.
- There is an apparent malformed `else if (strncasecmp (operand->buf, "*sp (", 4) == 0)` branch in `encode_indirect`; if this is verbatim source, it is a direct correctness/build risk.

Study notes:
- Read the file in three passes: directives/substitution system, instruction parsing/matching, then relocation/frag relaxation.
- The `.struct/.union` path is effectively a mini symbol-layout engine inside GAS; track `abs_section_offset`, `current_stag`, and `stag_add_field_symbols`.
- For encoding behavior, the key dispatch points are `is_type`, `operands_match`, and `encode_operand`; target opcode details live in template tables, not here.
- Endianness is target-specific: normal data is little-endian, but 32-bit words/floats are emitted “MS word first” via `tic54x_number_to_chars` and `md_atof`.
- Parallel instructions are unusual here: they may span one or two lines and are detected partly by line lookahead (`parallel_on_next_line_hint`).

## `sources/binutils-gdb/gas/config/tc-tic54x.h`
Purpose: target header that registers the C54x backend with GAS, defines assembler-target configuration macros, and declares the machine-dependent hooks implemented in `tc-tic54x.c`.

Important symbols/configuration:
- Target identity/config: `TC_TIC54X`, `TARGET_ARCH bfd_arch_tic54x`, `TARGET_BYTES_BIG_ENDIAN 0`, `OCTETS_PER_BYTE_POWER 1`, `WORKING_DOT_WORD 1`.
- Parser/syntax knobs: `MAX_OPERANDS 4`, `PARALLEL_SEPARATOR '|'`, `LABELS_WITHOUT_COLONS 1`, `NUMBERS_WITH_SUFFIX 1`, `DOLLAR_DOT 1`, `DOUBLEBAR_PARALLEL 1`, `KEEP_WHITE_AROUND_COLON 1`.
- `struct bit_info` is the shared ABI between directive emission and relax-time completion for `.space`, `.bes`, and `.field`; its `type` tags (`TYPE_SPACE`, `TYPE_BES`, `TYPE_FIELD`) are backend-private protocol values.
- `TC_FRAG_TYPE int` and `TC_FRAG_INIT` reserve `frag->tc_frag_data` for per-frag bit-offset bookkeeping.
- Hook-mapping macros connect GAS generic entry points to backend functions: `TC_START_LABEL_WITHOUT_COLON`, `TC_CONS_FIX_NEW`, `md_number_to_chars`, `tc_adjust_symtab`, `tc_unrecognized_line`, `md_parse_name`, `md_undefined_symbol`, macro lifecycle hooks, line hook, relax hooks, and `md_end`.

Dependencies:
- Assumes GAS core types and macros like `segT`, `fragS`, `expressionS`, `symbolS`, `bfd_reloc_code_real_type`, and `bfd`.
- Coupled tightly to `tc-tic54x.c`; most declarations are direct externs for that file’s functions.

Integration role:
- This header is the contract layer that makes GAS treat C54x as a special syntax/relocation target.
- It tells generic GAS code to delegate label recognition, cons relocations, undefined-symbol handling, macro lifecycle, line preprocessing, relaxation, and output encoding to this backend.

Risks:
- Many semantics are controlled by preprocessor macros rather than runtime logic; changing them can alter parser behavior globally and subtly.
- `struct bit_info` layout is effectively shared state across assembly and relaxation phases; incompatible edits in either file will break deferred bit allocation.
- `md_operand(X)` is defined away, so expression fallback is intentionally disabled here; unsupported syntactic cases must be handled elsewhere or will fail hard.

Study notes:
- This header is best read as an index of backend touchpoints into GAS.
- The most important macros for understanding behavior are the syntax flags, `TC_FRAG_TYPE`/`TC_FRAG_INIT`, and the hook redirections to `tic54x_*` functions.
- If tracing control flow from generic GAS into the backend, this file provides the map.
