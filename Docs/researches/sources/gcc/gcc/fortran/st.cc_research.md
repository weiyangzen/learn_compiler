# Research: sources/gcc/gcc/fortran/st.cc

## Purpose

`st.cc` owns construction and teardown of `gfc_code` executable-statement nodes in the Fortran front end. It provides the minimal lifecycle utilities needed to allocate statements, append them into singly linked statement lists, and recursively free the statement tree once later compilation stages are done with it.

Compared with `simplify.cc`, this file is narrow and infrastructural. Its main value is correctness of memory ownership across the many `EXEC_*` statement variants stored in `gfc_code`.

## Important APIs and Data Structures

- `gfc_code`: the statement node type handled throughout the file. Relevant fields observed here are:
  - `op`: statement opcode (`gfc_exec_op`)
  - `loc`: source location
  - `next`: sibling statement in the enclosing statement list
  - `block`: nested child statement list
  - `expr1` through `expr4`: generic attached expressions
  - `ext.*`: opcode-specific payload union members such as `block`, `actual`, `iterator`, `alloc`, `open`, `close`, `filepos`, `inquire`, `wait`, `dt`, `concur`, `oacc_declare`, `omp_clauses`, `omp_name`, `omp_namelist`, and `omp_variants`
- Global `gfc_code new_st`: a reusable scratch statement object reset by `gfc_clear_new_st`.
- `gfc_clear_new_st()`: zeroes `new_st` and sets its opcode to `EXEC_NOP`.
- `gfc_get_code(gfc_exec_op op)`: allocates a fresh `gfc_code`, initializes `op`, and snapshots `gfc_current_locus` into `loc`.
- `gfc_append_code(gfc_code *tail, gfc_code *new_code)`: appends a statement list to the end of another and returns the resulting tail pointer.
- `gfc_free_statement(gfc_code *p)`: frees payload owned by one statement node, but not the `gfc_code` allocation itself.
- `gfc_free_statements(gfc_code *p)`: recursively frees an entire linked tree of statements, including nested blocks and the node allocations.
- `gfc_free_association_list(gfc_association_list *assoc)`: helper for `ASSOCIATE`/block metadata cleanup, including integer bound expressions stored in array references.

## Control Flow

The construction path is straightforward:

1. `gfc_clear_new_st` prepares the global scratch object by zeroing it and setting a benign opcode.
2. `gfc_get_code` allocates a heap node with `XCNEW`, stamps the opcode, and records the current source locus.
3. `gfc_append_code` walks to the end of an existing singly linked list, connects `new_code`, then walks to the end of the appended segment and returns that last node as the new tail.

The destruction path is where most of the file's logic lives:

1. `gfc_free_statements` iterates through a linked statement list.
2. Before freeing the current node, it recursively frees `p->block` if present, so nested bodies are released depth-first.
3. It calls `gfc_free_statement` for opcode-specific payload cleanup.
4. It then `free`s the `gfc_code` node itself.

`gfc_free_statement` first releases generic attached expressions `expr1` through `expr4`, then switches on `p->op` to free opcode-specific payloads:

- Some opcodes own nothing beyond the generic fields and fall through the empty cases.
- Block-like opcodes free namespaces or case lists.
- Call-like opcodes free actual argument lists.
- Loop and concurrent constructs free iterators, locality lists, or forall iterators.
- I/O statements free their specialized open/close/file-position/inquire/wait/data-transfer payload structures.
- OpenACC and OpenMP statements free clause lists, names, namelists, or variant lists according to the opcode.
- `EXEC_DT_END` intentionally does not free `ext.dt` because the pointer is a duplicate alias.
- An unexpected opcode triggers `gfc_internal_error`, making exhaustive switch maintenance part of this file's contract.

`gfc_free_association_list` is also recursive. It selectively frees `start`, `end`, and `stride` expressions only when those expressions are present and typed as `BT_INTEGER`, then frees the rest of the list node-by-node.

## Dependencies

The file includes only:

- `config.h`
- `system.h`
- `coretypes.h`
- `gfortran.h`

That small include set reflects that it depends mainly on front-end-wide type declarations and deallocation helpers exposed through `gfortran.h`.

Concrete dependency calls visible in the file include:

- Expression cleanup: `gfc_free_expr`, `gfc_free_expr_list`
- Namespace and block cleanup: `gfc_free_namespace`, `gfc_free_case_list`, `gfc_free_association_list`
- Call/iterator cleanup: `gfc_free_actual_arglist`, `gfc_free_iterator`, `gfc_free_forall_iterator`
- Allocation/I/O cleanup: `gfc_free_alloc_list`, `gfc_free_open`, `gfc_free_close`, `gfc_free_filepos`, `gfc_free_inquire`, `gfc_free_wait`, `gfc_free_dt`
- OpenACC/OpenMP cleanup: `gfc_free_oacc_declare_clauses`, `gfc_free_omp_clauses`, `gfc_free_omp_namelist`, `gfc_free_omp_variants`
- Diagnostics and allocation support: `gfc_internal_error`, `XCNEW`, plain `free`
- Global source-location state: `gfc_current_locus`

## Integration Points

- Parser or semantic builders allocate executable statements through `gfc_get_code` and can use `new_st` as a temporary assembly object.
- Statement sequencing relies on `gfc_append_code` to maintain the front end's singly linked executable list representation before lowering to GCC GENERIC.
- Every producer of a `gfc_code` payload must match the ownership rules encoded in `gfc_free_statement`; the switch is effectively the deallocation side of the `gfc_code` union contract.
- Nested statement bodies interact with `gfc_free_statements` through the `block` field, so block-structured constructs depend on its recursive behavior.
- `ASSOCIATE` and block association metadata are integrated through `gfc_free_association_list`, which is called from the `EXEC_BLOCK` cleanup branch.

## Risks

- The `gfc_free_statement` switch must stay synchronized with `gfc_exec_op` and the `gfc_code::ext` union layout. Adding a new opcode without updating this file risks leaks, double frees, or `gfc_internal_error` crashes during cleanup.
- Ownership rules are nonuniform. `EXEC_DT_END` intentionally skips freeing `ext.dt` because it is a duplicate pointer, which means similar aliasing mistakes elsewhere would be easy to introduce.
- `gfc_append_code` performs linear traversal both on the existing tail input and on the appended chain. Passing a true tail pointer avoids one traversal, but misuse can make repeated appends unnecessarily expensive.
- Recursive freeing of nested blocks and association lists is simple but can become deep if pathological source constructs generate very long nested trees.
- `gfc_free_association_list` frees bound expressions only when their type is `BT_INTEGER`; if producers violate that invariant, ownership becomes ambiguous.

## Test/Build Signals

- This file is a memory-lifecycle hotspot. The best validation signal is stress coverage over many statement opcodes rather than arithmetic correctness.
- The exhaustive opcode switch and `gfc_internal_error ("gfc_free_statement(): Bad statement")` path indicate debug builds should catch missing maintenance immediately when new statement kinds are introduced.
- OpenMP/OpenACC coverage matters because those branches own distinct payload types and are easy to miss in ordinary language-feature tests.
- I/O statements (`OPEN`, `CLOSE`, `READ`, `WRITE`, `WAIT`, `INQUIRE`, file-position statements) also deserve cleanup-focused tests because each has its own deallocator.
- `gfc_get_code` snapshots `gfc_current_locus`, so parser tests that inspect diagnostics or generated statement metadata indirectly depend on this file behaving correctly.
