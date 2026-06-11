# Research: sources/binutils-gdb/gas/config/tc-tic54x.h

Source group: `group-000202-fb9df1fdd497`
Grouped report: `Docs/researches/groups/group-000202-fb9df1fdd497_research.md`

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
