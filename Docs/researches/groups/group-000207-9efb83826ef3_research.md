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

## `sources/binutils-gdb/gas/config/xtensa-relax.h`
Purpose: declares the public data model for Xtensa table-driven relaxations and the small API used to build/query relax tables.

Important symbols/configuration:
- Core containers: `TransitionTable`, `TransitionList`, `TransitionRule`.
- Match side: `Precondition`, `PreconditionList`, `CmpOp`.
- Replacement side: `BuildInstr`, `BuildOp`, `InstrType`.
- Option predicates: `ReqOptionList`/`ReqOrOptionList` encode `(OR ... ) AND (OR ... )` boolean structure with per-leaf negation via `is_true`.
- `OpType` defines operand semantics across matching and rewriting: raw constants/operands, transformed operand forms (`LOW8`, `HI24S`, `F32MINUS`, `LOW16U`, `HI16U`), and synthetic entities (`LITERAL`, `FREEREG`, `LABEL`).
- `enum flix_level` and external `produce_flix` expose extra state used by rule applicability.

Dependencies:
- Depends on `xtensa-isa.h` for `xtensa_opcode` and ISA-facing types.
- Consumers must also understand GAS/Xtensa-side option evaluation semantics; the header itself only defines storage.

Integration role:
- Serves as the contract between the parser/builder in `xtensa-relax.c` and the assembler code that later selects/apply relaxations.
- Encodes enough metadata for downstream code to test operand constraints, honor option predicates, synthesize literals/labels, and build replacement instruction streams.

Risks:
- `Precondition.op_data` is an `int` while some builder-side constant paths use `unsigned`; sign/width assumptions matter for large immediates.
- The option representation is flexible, but only some option names are evaluable at table-build time; consumers must correctly handle deferred predicates in `TransitionRule.options`.
- `OpType` is effectively ABI-like inside GAS Xtensa relaxation code: adding new operand transforms requires synchronized parser, builder, and evaluator changes.

Study notes:
- `Precondition` semantics are asymmetric: `op_num` is always the source operand being checked, while `typ` decides whether `op_data` means another operand index or a constant.
- `BuildOp` is the inverse mapping: it tells the relaxer how to populate a destination operand from a constant, a source operand, a generated literal/label, or a transformed source operand.
- `transition_cmp_fn` allows callers to impose per-opcode rule ordering when tables are constructed.
