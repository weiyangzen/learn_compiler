# Chunk Research: chunk_e016acfc61c3_0002

Source path: `sources/valgrind/perf/tinycc.c`
Line range: 7564-15966

## Scope and Role

This chunk contains a large middle section of TinyCC's inlined source. It starts in the lexer/preprocessor support code, covers macro definition and substitution, tokenization, literal parsing, most C expression/type/declaration parsing, generic value-stack code generation, initializer handling, function and translation-unit compilation, public macro-definition helpers, and then enters the inlined i386 assembler support under `CONFIG_TCC_ASM` and `TCC_TARGET_I386`.

The chunk is executable compiler front-end and assembler table logic, not a passive data header. It is highly stateful: most routines operate on global parser/compiler state such as `file`, `ch`, `tok`, `tokc`, `macro_ptr`, `parse_flags`, `tok_flags`, `vtop`, `local_stack`, `global_stack`, `define_stack`, `tcc_state`, and section globals.

The line range begins immediately after a preceding comment context for end-of-buffer handling, and it ends inside the second generated pass over the i386 assembler opcode macro list, at the `sidt` entry. The i386 assembler table and likely parser/encoder routines continue after this chunk.

## Visible API Surface

- Lexing and preprocessing helpers:
  - `handle_eob`, `inp`, `handle_stray`, `handle_stray1`, `minp`, `parse_line_comment`, `parse_comment`, `is_space`, `skip_spaces`, and `parse_pp_string` advance buffered input while handling end-of-buffer sentinels, escaped newlines, comments, and raw preprocessor strings.
  - `preprocess_skip` skips inactive conditional-preprocessor regions, balancing nested `#if`/`#endif` pairs and stopping at active `#else`, `#elif`, or `#endif`.
  - `save_parse_state` and `restore_parse_state` snapshot only line number, macro pointer, token, and token value.
- Token string and macro APIs:
  - `tok_str_new`, `tok_str_free`, `tok_str_realloc`, `tok_str_add`, `tok_str_add2`, `tok_str_add_tok`, `TOK_GET`, and `tok_ext_size` implement compact token-stream storage used by macros, inline functions, and replayed initializers.
  - `define_push`, `define_undef`, `define_find`, `free_defines`, `parse_define`, `macro_arg_subst`, `macro_subst_tok`, `macro_twosharps`, `macro_subst`, `next`, `next_nomacro`, and `unget_tok` implement macro definition, lookup, expansion, argument substitution, stringizing, token pasting, recursion suppression, and one-token pushback.
  - Public helpers `tcc_define_symbol` and `tcc_undefine_symbol` parse or remove preprocessor symbols for embedding/API use.
- Include and pragma support:
  - `hash_cached_include`, `search_cached_include`, and `add_cached_include` manage include-guard skip caching keyed by include type and filename.
  - `pragma_parse` supports `#pragma pack` push/pop/set/reset.
  - `preprocess` handles `#define`, `#undef`, `#include`, `#include_next`, `#if`, `#ifdef`, `#ifndef`, `#else`, `#elif`, `#endif`, `#line`, `#error`, `#warning`, and `#pragma`.
- Literal/token parsing:
  - `parse_escape_string` converts C escapes for narrow and wide strings/chars.
  - `bn_lshift`, `bn_zero`, and `parse_number` parse integer, decimal floating, hexadecimal floating, and TCC binary constants into `tok`/`tokc`.
  - `next_nomacro1` is the main scanner for identifiers, preprocessing numbers, string/char literals, comments, operators, punctuation, preprocessor directives at beginning of line, and EOF/include-stack transitions.
- Value-stack and generic codegen helpers:
  - Stack/value helpers include `vsetc`, `vpushi`, `vpush_ref`, `external_global_sym`, `external_sym`, `vpush_global_sym`, `vset`, `vseti`, `vswap`, `vpushv`, `vdup`, `vpop`, `gv`, `gv2`, `lexpand`, `lbuild`, `vrotb`, `vrott`, and target-conditional `lexpand_nr`/`vnrott`.
  - Register and lvalue helpers include `save_reg`, `get_reg_ex`, `get_reg`, `save_regs`, `move_reg`, `gaddrof`, optional `gbound`, `gv_dup`, `lvalue_type`, and `indir`.
  - Operation/cast helpers include `gen_opl`, `gen_opic`, `gen_opif`, `gen_op`, `gen_cvt_itof1`, `gen_cvt_ftoi1`, `force_charshort_cast`, `gen_cast`, `gen_assign_cast`, `vstore`, and `inc`.
- Type/declaration APIs:
  - `type_size`, `mk_pointer`, `is_compatible_func`, `is_compatible_types`, `type_to_str`, `parse_attribute`, `struct_decl`, `parse_btype`, `convert_parameter_type`, `post_type`, `type_decl`, `parse_expr_type`, and `parse_type` implement C/GNU type construction and compatibility checks.
  - `func_decl_list`, `gen_function`, `gen_inline_functions`, and `decl` parse old-style function parameter declarations, generate function bodies, defer static inline bodies as token strings, and process global/local declarations.
- Expression and statement parsing:
  - `unary`, `uneq`, `expr_prod`, `expr_sum`, `expr_shift`, `expr_cmp`, `expr_cmpeq`, `expr_and`, `expr_xor`, `expr_or`, `expr_land_const`, `expr_lor_const`, `expr_land`, `expr_lor`, `expr_eq`, `gexpr`, `expr_type`, `unary_type`, `expr_const1`, `expr_const`, `is_label`, and `block` implement recursive-descent expression and statement parsing with code generation.
- Initializer APIs:
  - `decl_designator`, `init_putv`, `init_putz`, `decl_initializer`, and `decl_initializer_alloc` handle array/struct designators, string initializers, compound literals, global relocations, local stores, zero fill, unknown array sizing, and bounds metadata.
- Compile entry points:
  - `preprocess_init` initializes per-compilation preprocessor/parser stacks.
  - `tcc_compile` compiles the current `file`, initializes builtin types, emits debug/file symbols, parses declarations, frees per-file defines, emits referenced inline functions, and resets global symbols.
  - Under `LIBTCC`, `tcc_compile_string` builds a synthetic `BufferedFile` around an input string and calls `tcc_compile`.
- i386 assembler structures and tables:
  - Under `CONFIG_TCC_ASM`/`TCC_TARGET_I386`, this chunk defines `ASMInstr`, `Operand`, opcode/operand flag macros, `reg_to_size`, `test_bits`, the first `asm_instrs[]` table pass, and the beginning of the second `op0_codes[]` table pass.
  - Visible instruction groups include zero-operand opcodes, string operations, bit operations, prefixes, system opcodes, moves, pushes/pops, exchanges, I/O, LEA, far loads, arithmetic/test/inc/dec/unary arithmetic, shifts, calls/jumps/returns, conditional jumps/setcc, x87 FPU operations, segment/system descriptor operations, and a visible MMX subset in the first table pass.

## Control Flow

Input scanning flows through `next()` for normal parsing. `next()` calls `next_nomacro()`, which either reads from `macro_ptr` token arrays or delegates to `next_nomacro1()` for source text. `next_nomacro1()` recognizes beginning-of-line `#` directives and dispatches to `preprocess()`, handles include stack unwinding at EOF, updates line flags, and produces raw tokens. `next()` then performs macro expansion when preprocessing is enabled and converts `TOK_PPNUM` tokens to typed numeric constants when `PARSE_FLAG_TOK_NUM` is set.

Preprocessor directives run as a nested state machine. `preprocess()` temporarily enables preprocessing, numeric tokens, and linefeed reporting; parses the directive; may push a new `BufferedFile` for `#include`; may skip inactive branches with `preprocess_skip`; and restores the previous parse flags before returning. Include guard optimization depends on recognizing `#ifndef` at file start and the matching `#endif` at end of file, then caching the include on include-stack pop.

Macro substitution has a two-level flow. `macro_subst_tok()` handles special macros and function-like macro argument collection, then calls `macro_arg_subst()` and `macro_subst()` with a `nested_list` to prevent recursive expansion. `macro_subst()` first invokes `macro_twosharps()` for token pasting, then walks the token stream and expands eligible macro identifiers. Function-like macro detection may temporarily resume file-stream reading after a macro stream ends via `struct macro_level`.

Expression parsing is recursive descent ordered by C precedence. `unary()` handles constants, identifiers, strings, casts, compound literals, statement expressions, builtins, unary operators, function calls, subscripting, field access, and post-increment/decrement. Higher-level functions fold assignments, binary operators, logical short-circuiting, conditional `?:`, and comma expressions. Constant-expression mode toggles `const_wanted`; type-query mode toggles `nocode_wanted`.

Generic code generation operates on the `SValue` stack. `gv()` materializes the top value into a register, loading lvalues, storing float constants in data sections, splitting `long long`, and honoring bounds-check flags. `gen_op()` chooses pointer arithmetic, floating operations, `long long` helper sequences, or integer operations, then delegates to target-specific hooks (`gen_opi`, `gen_opf`, conversion hooks, branch hooks). Statement parsing in `block()` emits branch chains through `gtst`, `gjmp`, `gsym`, `gjmp_addr`, and `gsym_addr`.

Declaration parsing flows from `decl()` to `parse_btype()` and `type_decl()`. Function definitions call `gen_function()` immediately unless they are `static inline`, in which case their tokenized body is stored on the symbol and later replayed by `gen_inline_functions()` if referenced. Variables and compound literals are allocated through `decl_initializer_alloc()`, which may replay initializer tokens twice to infer unknown array size before actual allocation and initialization.

Assembler table construction is compile-time macro expansion. `asm_instrs[]` defines macros so `DEF_ASM_OP*` emits structured `ASMInstr` entries and ignores plain zero-operand definitions where appropriate; `op0_codes[]` redefines the same macros so only zero-operand opcode values are emitted. The duplicated inlined `i386-asm.h` lists must remain synchronized.

## State Model

- Source input state is held in the global `file` (`BufferedFile`) plus `ch`, `file->buf_ptr`, `file->buf_end`, `file->line_num`, include-stack pointers, and per-file include-guard fields.
- Token state is global: `tok`, `tokc`, `tok_flags`, `parse_flags`, `macro_ptr`, `macro_ptr_allocated`, the unget buffer, `tokcstr`, `token_buf`, token hashes, and token symbol tables.
- Macro state is stored in `define_stack`, `table_ident[*]->sym_define`, per-macro `Sym` records, token-string buffers, and the temporary `nested_list` used during expansion.
- Label state is split between `global_label_stack`, `local_label_stack`, and `table_ident[*]->sym_label`. Labels track declared, forward, and defined states; GNU address-of-label references can force symbol emission.
- Type state is encoded in `CType.t` bitfields plus `CType.ref` symbols. Struct/union/enum tags and fields are represented by `Sym` chains; function prototypes use a synthetic function symbol whose `next` chain holds parameters; arrays/pointers use anonymous symbols to store pointed/element type and array length.
- Codegen state uses the global value stack `vstack`/`vtop`. Each `SValue` carries type, primary/secondary register or storage flags, constants, symbols, and lvalue metadata. `long long` uses `r2`; bitfields encode position/width in type bits.
- Storage and object state is spread across `loc` for local stack offsets, `data_section`, `bss_section`, `text_section`, optional bounds sections, current `cur_text_section`, symbol tables, relocation records, and debug/stabs emitters.
- Function compilation state includes `funcname`, `func_vt`, `func_vc`, `func_ind`, `ind`, `rsym`, local/global symbol stacks, and target prolog/epilog side effects.
- Assembler state visible here is mostly static table state: opcode flags, operand type bitsets, condition-code mapping, instruction descriptors, and zero-operand opcode arrays.

## Dependencies and Integration Points

- This chunk depends on earlier definitions for token constants, type/value flags, global variables, `TCCState`, `BufferedFile`, `Sym`, `TokenString`, `CString`, `Section`, `CType`, `SValue`, `AttributeDef`, ELF/stabs constants, register classes, and target register constants.
- Lexer and preprocessor routines depend on support helpers such as `tcc_peekc_slow`, `error`, `warning`, `expect`, `skip`, `tok_alloc`, `tok_alloc_new`, `get_tok_str`, `sym_push`, `sym_push2`, `sym_find`, `sym_find2`, `sym_free`, `sym_pop`, `global_identifier_push`, `dynarray_add`, string helpers, and `tcc_open`/`tcc_close`.
- Numeric and string parsing depend on C library calls and macros including `strtod`, `strtof`, `strtold`, `ldexp`, `errno`, `time`, `localtime`, `snprintf`, character classification helpers, and `LDOUBLE_SIZE`/alignment configuration.
- Generic codegen depends heavily on target-specific functions and globals outside this chunk: `load`, `store`, `gen_opi`, `gen_opf`, `gen_cvt_*`, `gfunc_call`, `gfunc_prolog`, `gfunc_epilog`, `gtst`, `gjmp`, `gsym`, `ggoto`, `o`, `psym`, `encbranch`, and register class tables.
- Initializer and object allocation logic integrates with section management and relocation helpers: `section_ptr_add`, `section_realloc`, `find_section`, `put_extern_sym`, `put_elf_sym`, `put_stabs*`, and `greloc`.
- Bounds checking is conditional on `CONFIG_TCC_BCHECK`/`do_bounds_check` and calls `gen_bounded_ptr_add`, `gen_bounded_ptr_deref`, and uses bounds sections that are defined elsewhere.
- Inline assembly handling calls `asm_instr()` and `asm_global_instr()`, but their implementations are outside this visible range. The assembler data structures and opcode tables visible here are consumed by later assembler parser/encoder code.
- The `tcc_compile_string` API is only visible under `LIBTCC`; compile behavior outside library mode depends on file-opening entry points located outside this chunk.

## Risks and Invariants

- The scanner assumes `CH_EOB` and escaped-newline handling are correct at buffer boundaries. Off-by-one or stale `file->buf_ptr` updates can mis-tokenize source, lose line numbers, or incorrectly report EOF.
- `save_parse_state()` intentionally saves only a small subset of parser state. It is suitable for initializer replay in this chunk, but not for arbitrary include/macro/file context restoration.
- Token-string storage packs variable-sized token payloads into `int` arrays and casts embedded `CString` layouts. Alignment, size, and `LDOUBLE_SIZE` assumptions are critical.
- Macro expansion mutates global `macro_ptr` and uses manual ownership of token strings. Missed frees, incorrect `macro_ptr_allocated`, or bad `can_read_stream` restoration can cause leaks, use-after-free, or skipped tokens.
- `##` token pasting validates only selected token combinations and warns on invalid pastes. The chunk itself notes a security-sensitive weak spot around GNU varargs comma deletion before `##`.
- Include guard caching is heuristic. It relies on a top-of-file `#ifndef` and an end-of-file `#endif`; unusual comments, directives, or nested includes can defeat or confuse caching.
- Numeric parsing has documented limitations: hex/binary float overflow is not handled robustly, long double hex conversion is "not large enough", and integer overflow detection is marked unreliable.
- Many routines assume single-pass compilation. Examples include local bounds tracking, inline-function body replay, incomplete array sizing, and common-symbol handling.
- `gen_cast()` contains delayed char/short cast logic that the code itself marks as potentially incorrect for cascaded casts. It also appears to use `vtop->c.d` for some float-to-int constant conversions even when the source is `float` or `long double`, so this path needs cross-checking against surrounding TCC vintage behavior.
- Bitfield masks use expressions such as `(1 << bit_size) - 1`; a full-width or near-full-width signed shift would be risky. The struct parser tries to avoid some full-width bitfield handling, but initializer/store code still depends on encoded bit sizes being sane.
- `vstore()` relies on ordering assumptions for `long long` second-register stores and target `store()` behavior. Target changes could break this invariant.
- Statement expression and GNU extension paths deliberately accept nonstandard forms, including `&&label`, computed goto, case ranges, omitted middle operand in `?:`, and old-style function definitions. These paths depend on label and jump patching state being balanced.
- `decl_initializer_alloc()` replays initializer token strings for unknown array size. Any initializer with side effects in tokenization, macro time-dependent expansion, or state not captured by `save_parse_state()` is a potential mismatch.
- `tcc_compile()` calls `gen_inline_functions()` after `free_defines()`. Static inline bodies stored as token strings must not depend on macro definitions that have been freed unless already expanded into their token stream.
- The assembler opcode tables are generated by repeated macro-list expansion. Any edit to one pass without the other, or any mistaken macro definition before the inlined list, can desynchronize opcode lookup and zero-operand opcode arrays.
- The line range ends before the assembler instruction list is complete, so treating visible tables as complete would be incorrect.

## Unresolved Cross-Chunk References

- Lines before 7564 contain the beginning of the lexer/end-of-buffer comment and the definitions of many globals, token IDs, type flags, structures, memory helpers, symbol helpers, section helpers, and target codegen hooks used throughout this chunk.
- `tcc_peekc_slow`, low-level character/token allocation helpers, symbol table operations, diagnostics, string buffer helpers, include-file opening, section allocation, relocation, stabs/debug emission, and ELF symbol routines are referenced but not defined in this chunk.
- Target-specific codegen and ABI functions (`load`, `store`, `gen_opi`, `gen_opf`, conversion hooks, function-call/prolog/epilog hooks, branch emitters, bound-check helpers, and register constants/classes) are outside this range.
- The `CONFIG_TCC_ASM` path calls `asm_instr()` and `asm_global_instr()` before their visible definitions; their parser and encoder logic likely appears after this chunk.
- The i386 assembler opcode list starts in this chunk but continues beyond line 15966. The first `asm_instrs[]` table is complete by line 15609, but `op0_codes[]` is still in progress at the chunk boundary.
- Compile entry points for normal file compilation outside `LIBTCC`, command-line driver integration, state creation/destruction, and final linking/output generation are outside this range.
