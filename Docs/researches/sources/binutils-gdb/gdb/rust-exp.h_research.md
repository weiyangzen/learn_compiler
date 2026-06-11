# Research: sources/binutils-gdb/gdb/rust-exp.h

Source group: `group-000351-2d743f49322b`
Grouped report: `Docs/researches/groups/group-000351-2d743f49322b_research.md`

## `sources/binutils-gdb/gdb/rust-exp.h`
- Purpose: declares Rust-specific expression operations layered onto GDB’s generic expression-operation framework.
- Important symbols:
  - `eval_op_rust_complement`, `eval_op_rust_array`: helper evaluators bound into template aliases.
  - `rust_unop_compl_operation`, `rust_array_operation`: opcode-specialized aliases.
  - Rust-specific operation classes: `rust_unop_ind_operation`, `rust_subscript_operation`, `rust_unop_addr_operation`, `rust_range_operation`, `rust_struct_anon`, `rust_structop`, `rust_aggregate_operation`, `rust_parenthesized_operation`.
- Dependencies/integration:
  - Built on `expop.h` abstractions like `unop_operation`, `binop_operation`, `tuple_holding_operation`, `structop_base_operation`.
  - This header is the shared contract between Rust parser (`rust-parse.c`) and evaluator/printer logic (`rust-lang.c`).
- Risks:
  - Several operations depend on runtime type inspection and `dynamic_cast` (`rust_unop_addr_operation` special-cases subscript slicing).
  - `rust_parenthesized_operation` deliberately lies about `opcode()` (`UNOP_PLUS`) to avoid introducing a dedicated opcode.
- Study notes: the interesting boundary is that parsing creates these operation nodes, but real Rust semantics are implemented later in `evaluate()` overrides.
