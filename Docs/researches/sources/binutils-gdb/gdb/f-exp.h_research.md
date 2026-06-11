# Research: sources/binutils-gdb/gdb/f-exp.h

Source group: `group-000302-b150ebbeeefa`
Grouped report: `Docs/researches/groups/group-000302-b150ebbeeefa_research.md`

## `sources/binutils-gdb/gdb/f-exp.h`
- Purpose: declares Fortran-specific expression evaluators and expression-tree operation classes for intrinsic functions, bounds/range handling, ambiguous arglists, and structure access.
- Important symbols: evaluator declarations such as `eval_op_f_abs`, `eval_op_f_mod`, `eval_op_f_ceil`, `eval_op_f_floor`, `eval_op_f_cmplx`, `eval_op_f_array_size`, `eval_op_f_array_shape`, `eval_op_f_rank`, `eval_op_f_loc`, `eval_op_f_associated`, `eval_op_f_allocated`; template op wrappers `fortran_kind_2arg` and `fortran_kind_3arg`; custom ops `fortran_range_operation`, `fortran_undetermined`, `fortran_bound_{1,2,3}arg`, `fortran_structop_operation`.
- Dependencies: built on `expop.h` operation templates like `unop_operation`, `binop_operation`, `tuple_holding_operation`; types `value`, `type`, `expression`, `exp_opcode`, `noside`.
- Integration role: this header is the bridge between parsing and evaluation for Fortran expressions. It binds parse-time opcode shapes to runtime evaluator functions and carries kind-argument forms explicitly.
- Risks: overload-heavy API increases coupling between parser construction and evaluator signatures; `fortran_range_operation::evaluate` hard-errors outside slice contexts, so misuse in parser/evaluator plumbing is user-visible.
- Study notes: the `using` aliases are effectively the Fortran intrinsic registry; `fortran_undetermined` is especially important because F77 syntax ambiguity is intentionally deferred to evaluation time.
