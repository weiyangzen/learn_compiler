# Research: sources/gcc/gcc/fortran/trans-stmt.h

## Purpose

`trans-stmt.h` is the public declaration surface for gfortran statement translation. It exposes the `gfc_trans_*` entry points that lower parsed/executive Fortran statement nodes (`gfc_code *`) into GCC GENERIC `tree` nodes. The header is intentionally narrow: it does not implement logic itself, but it defines which statement families are owned by statement translation and which adjacent subsystems are expected to participate.

The file also marks the layering rule for this area. `gfc_trans_code` is the main dispatcher that translates an executable statement, `gfc_trans_code_cond` is a wrapper used when loop or I/O result conditions must be threaded through nested bodies, and the comment explicitly says other `gfc_trans_*` routines are expected to be reached through `gfc_trans_code` rather than called ad hoc.

## Important APIs/Data Structures

- `tree gfc_trans_code (gfc_code *)`
  Central statement translator. Callers hand it a frontend statement node and receive a fully translated GCC tree.
- `tree gfc_trans_code_cond (gfc_code *, tree)`
  Variant used when enclosing control flow needs an extra condition, for example implied-DO or loop exit/error propagation.
- Statement translators declared from `trans-stmt.cc`
  Examples include `gfc_trans_if`, `gfc_trans_do`, `gfc_trans_select`, `gfc_trans_where`, `gfc_trans_allocate`, `gfc_trans_deallocate`, `gfc_trans_sync`, `gfc_trans_lock_unlock`, and coarray/team operations such as `gfc_trans_form_team`.
- Cross-module declarations
  The header also exposes statement-adjacent translators implemented elsewhere:
  `trans-expr.cc` for assignments and pointer assignments,
  `trans-openmp.cc` for OpenMP/OpenACC directives,
  `trans-io.cc` for I/O statements.

Primary data types are referenced, not defined, here:

- `gfc_code`
  Frontend IR node for executable statements and statement blocks.
- `tree`
  GCC GENERIC tree node used as the lowered output.
- `gfc_namespace`
  Used for OpenMP/OpenACC declaration lowering entry points.
- `gfc_exec_op`
  Operation discriminator for sync/lock/event translation.
- `gfc_omp_namelist`
  OpenMP allocation metadata passed into allocation lowering.
- `struct sync_stat`, `gfc_se`
  Support structures used by coarray synchronization lowering.

## Control Flow

The header describes a dispatcher-oriented flow:

1. Frontend or surrounding translator code calls `gfc_trans_code` for a `gfc_code` statement node.
2. `gfc_trans_code` selects the specialized translator based on statement kind.
3. Specialized translators may delegate expression lowering, array scalarization, OpenMP lowering, or runtime helper calls to adjacent modules.
4. A GCC `tree` representing the statement or full block is returned to the caller.

`gfc_trans_code_cond` exists because not all statement lowering is context-free. Certain loops and generated statement bodies need a shared exit condition injected while still reusing the normal dispatcher.

## Dependencies

This header depends on type visibility from broader gfortran/GCC frontend headers, especially definitions for `tree`, `gfc_code`, `gfc_namespace`, `gfc_exec_op`, `gfc_se`, and OpenMP/coarray support structs. It is also a dependency hub for multiple translation source files because it centralizes prototypes for statement-related lowering routines across:

- expression lowering
- statement lowering
- OpenMP/OpenACC lowering
- I/O lowering

## Integration Points

- Parser/frontend executable IR
  `gfc_code *` is the input contract, so all executable frontend nodes eventually meet this interface.
- Statement implementation file
  `trans-stmt.cc` provides most of the non-I/O, non-directive statement implementations declared here.
- Neighbor translators
  `trans-expr.cc`, `trans-io.cc`, and `trans-openmp.cc` consume and provide declarations through this header, making it the connective tissue for statement lowering.
- Runtime and backend tree generation
  The returned `tree` objects feed later GENERIC/GIMPLE lowering and ultimately backend optimization/code generation.

## Risks

- High coupling by prototype surface
  This file aggregates declarations from several translation units, so signature drift can break builds broadly.
- Weak encapsulation
  The comment that “all other `gfc_trans_*` should only need be called by `gfc_trans_code`” is a convention, not an enforced interface boundary.
- Statement coverage ambiguity
  Because the dispatcher implementation is not visible here, the header alone cannot prove that every `EXEC_*` form has a matching route; consumers must stay synchronized with `trans-stmt.cc`.
- Cross-module churn
  Adding new statement kinds often requires editing both this header and one or more implementation files, increasing the risk of partial integration.

## Test/Build Signals

- Build signal
  This header is compile-critical. Any missing declaration, signature mismatch, or stale prototype should fail C++ compilation in the gfortran frontend.
- Link signal
  Declarations without matching definitions in the linked translation units would surface as linker errors.
- Behavioral signal
  Regressions tend to appear in Fortran frontend tests covering control flow, allocation, WHERE/FORALL, coarrays, and directive statements because those pathways are routed through these declarations.
