# Research: sources/binutils-gdb/gas/config/xtensa-relax.c

Source group: `group-000207-9efb83826ef3`
Grouped report: `Docs/researches/groups/group-000207-9efb83826ef3_research.md`

## `sources/binutils-gdb/gas/config/xtensa-relax.c`
Purpose: builds GAS Xtensa relaxation tables at runtime from compact string specifications. The file defines a small DSL for instruction-match patterns and replacement sequences, parses that DSL, filters rules by target/configuration support, and emits `TransitionRule` graphs used for simplify and widen relaxations.

Important symbols/configuration:
- `widen_spec_list` and `simplify_spec_list` are the authoritative rule databases. They encode narrowing/widening, branch expansion, loop expansion, literal generation, `const16`/`l32r` fallback sequences, and wide-branch preference ordering.
- Local parser/IR structs: `insn_templ`, `insn_pattern`, `insn_repl`, `opname_map`, `precond_list`, `split_rec`.
- Builders: `build_transition_table`, `build_transition`, `append_transition`, plus helpers that append preconditions and output operands/instructions.
- Special operand transforms are hardcoded via `OpType` and helpers such as `operand_function_HI24S`, `operand_function_LOW8`, `operand_function_HI16U`, `operand_function_LOW16U`, `operand_function_F32MINUS`.
- Rule applicability depends on Xtensa config macros and state: `XCHAL_HAVE_DENSITY`, `XCHAL_HAVE_L32R`, `XCHAL_HAVE_CONST16`, `XCHAL_HAVE_LOOPS`, `XCHAL_HAVE_WIDE_BRANCHES`, `XCHAL_HAVE_PREDICTED_BRANCHES`, `XCHAL_HAVE_BOOLEANS`, and `produce_flix`.

Dependencies:
- GAS allocator/assert/error infrastructure from `as.h` (`XNEW`, `XNEWVEC`, `gas_assert`, `as_warn`, `as_fatal`).
- Xtensa ISA queries from `xtensa-isa.h` and `xtensa_default_isa` from BFD.
- Public transition structures/API from `xtensa-relax.h`.
- Dynamic config header `xtensa-dynconfig.h` for `XCHAL_HAVE_*` feature tests.

Integration role:
- This is the implementation behind `xg_build_widen_table` and `xg_build_simplify_table`.
- It bridges human-maintained textual relax specs into opcode-indexed transition tables consumable by later Xtensa assembler relaxation logic.
- It also exposes the operand-function dispatch used when emitted build ops need transformed immediates.

Risks:
- Parser is deliberately simple: `parse_constant` accepts only unsigned decimal text, and delimiter handling assumes `|` and `?` appear only as DSL separators.
- `enter_opname_n`/`enter_opname` allocate new nodes but never link them into `local_opnames`; visible code therefore defeats intended interning/pointer-equality sharing and may leak repeated names unless linkage happens elsewhere.
- `clear_insn_repl` frees nested template storage but not the `insn_repl_e` node itself; `clear_req_option_list`/`clear_req_or_option_list` null pointers without freeing container nodes. Visible code suggests cleanup leaks in table-build paths.
- `wide_branch_opcode` uses a fixed 20-byte buffer with `strcpy`/`strcat`; safety depends on opcode name lengths staying within that bound.
- Ordering in `widen_spec_list` is semantically significant, especially for wide-branch vs branch-around expansions; accidental reordering can change generated code quality or correctness.
- Rule caching is global/static per table builder, so the first `cmp` passed wins for the process.

Study notes:
- The DSL supports bound operands (`%x`), constants, preconditions (`| %a!=%b`), option predicates (`? IsaUse...`), synthetic `LABEL`/`LITERAL`, and operand rewrite functions.
- `build_transition` derives implicit equality constraints when the same operand variable appears multiple times in a pattern, then appends explicit preconditions from the DSL.
- Replacement operands can reference source operands, generated labels/literals, fixed registers encoded as names like `a0`, or special pseudo-operand `FREEREG`.
- `transition_applies` partially evaluates configuration-dependent options up front; non-configuration options remain attached to the rule for later evaluation.
