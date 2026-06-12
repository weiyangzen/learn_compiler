# Research: sources/gcc/gcc/algol68/a68-parser-prelude.cc

## Purpose

`a68-parser-prelude.cc` constructs the Algol 68 standard environment used by the parser and semantic phases. It defines built-in modes, their equivalence and row/ref relationships, installs standard identifiers, priorities, and operators into the standenv symbol table, and optionally loads GNU and POSIX extensions when strict mode is disabled.

## Important APIs and Data Structures

The main entry point is `a68_make_standard_environ()`.

Core helpers are:

- `add_a68_standenv(...)`: allocates a `TAG_T`, fills its metadata, and inserts it into the appropriate list inside `A68_STANDENV`,
- `a68_proc(MOID_T *m, ...)`: builds procedure modes from a result mode and variadic argument mode list,
- `a68_idf`, `a68_op`, `a68_prio`, and `a68_mode`: convenience wrappers for inserting identifiers, operators, priorities, and standard modes,
- `stand_moids()`: seeds the canonical mode graph,
- `stand_prelude()`, `gnu_prelude()`, and `posix_prelude()`: populate environment bindings and external revelations.

Important data structures and globals include:

- `MOID_T`, `PACK_T`, `TAG_T`, and `TABLE_T` from the frontend core,
- `A68_STANDENV` as the global standard-environment table,
- numerous shared mode globals such as `M_INT`, `M_STRING`, `M_REF_STRING`, `M_PROC_VOID`, `M_ROW_REAL`, and caches stored through `A68_MCACHE(...)`,
- `LOWERER_T` values that link semantic tags to lowering/runtime implementations.

## Control Flow

`a68_make_standard_environ` runs in a clear sequence:

1. call `stand_moids()` to allocate the base `MOID_T` graph,
2. initialize commonly reused cached proc modes in `A68_MCACHE`,
3. call `stand_prelude()` to install the core language environment,
4. when strict mode is off, extend with `gnu_prelude()` and `posix_prelude()`.

`stand_moids()` is the foundational stage. It defines primitive scalar modes, precision variants, row/row-row/ref/flex forms, explicit equivalence links such as `STRING == FLEX [] CHAR`, structural equivalents for complex numbers and semaphores, and a small set of commonly reused proc modes.

`stand_prelude()` then creates the user-visible environment:

- standard identifiers for constants and library procedures,
- operator priorities,
- monadic and dyadic operator declarations across numeric, boolean, string, bits, bytes, rows, complex, and transput domains,
- optional external revelation loading through `a68_extract_revelation`.

`gnu_prelude()` adds non-standard priorities, identifiers, and operators such as `XOR`, `ELEMS`, `SET`, `CLEAR`, `TEST`, and extra numeric constants.

## Dependencies

This file depends heavily on shared parser/runtime machinery from `a68.h`:

- mode allocation helpers like `a68_add_mode`, `a68_add_mode_to_pack`, `a68_count_pack_members`, and `a68_register_extra_mode`,
- tag/token helpers like `a68_new_tag`, `a68_add_token`, and `a68_find_keyword`,
- numerous lowering hooks such as `a68_lower_plus_int`, `a68_lower_random`, and `a68_lower_re2`,
- global job and option state in `A68_JOB`, `TOP_MOID`, `A68_STANDENV`, and `OPTION_STRICT`.

It also depends on the broader GCC configuration environment for things like `flag_building_libga68`.

## Integration Points

This file is an upstream dependency for almost every later parser phase:

- the lexical/parser front end uses the standenv's keywords and tags as shared canonical objects,
- the mode checker resolves identifiers and operators against `A68_STANDENV`,
- structural equivalence and coercion logic rely on the explicit `EQUIVALENT`, `NAME`, `SLICE`, `DEFLEXED`, and `HAS_ROWS` relationships established here,
- lowering/codegen uses `LOWERER` values attached to standard tags to connect built-ins to implementations.

The optional `a68_extract_revelation` calls also connect the parser to external library/module content.

## Risks

- `stand_moids()` builds a dense graph of interrelated modes. A wrong `SUB`, `NAME`, `SLICE`, `EQUIVALENT`, or `DEFLEXED` link can break coercion, selection, or equivalence in distant phases.
- Prelude declarations are manually enumerated. Missing an overload or priority would manifest as later operator-resolution failures rather than a local build error.
- The file mixes standard and extension namespaces using the same insertion path, so `portable` flags and strict-mode gating matter for language conformance.
- Many built-ins depend on matching `MOID_T` shapes and lowering hooks exactly. A mismatch between declared mode and lowering implementation would create semantic/runtime inconsistencies.
- Revelation loading is conditional on `flag_building_libga68`. That means build mode changes the resulting standenv content.

## Test/Build Signals

Useful signals are:

- successful creation of the standard environment before semantic analysis starts,
- operator lookup in the mode checker should find standard arithmetic, relational, string, bits, row, and complex operators installed here,
- strict mode should exclude GNU/POSIX extensions, while non-strict mode should admit them,
- any regression in core aliases such as `STRING`, row slicing, reference names, or proc caches will usually surface as widespread mode-checking failures rather than isolated prelude errors.
