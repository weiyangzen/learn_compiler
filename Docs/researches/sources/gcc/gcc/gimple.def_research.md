# Research: sources/gcc/gcc/gimple.def

## Purpose

`gimple.def` is the declarative source of truth for GCC’s GIMPLE statement code enumeration. Each `DEFGSCODE` entry binds a symbolic `GIMPLE_*` code to a printable name and a structural classification (`GSS_*`). The file does not implement behavior directly; instead it drives generated enums and tables consumed by `gimple.h`, `gimple.cc`, and related infrastructure.

Among the listed files, this is the schema layer. `gimple.cc` includes it multiple times with different macro definitions to derive runtime lookup tables such as `gimple_code_name[]` and `gss_for_code_[]`.

## Important APIs and data structures

The file itself exposes no functions, but its important data model is:

- `DEFGSCODE(GIMPLE_symbol, "printable name", GSS_symbol)`

Key categories defined in the file include:

- Core control-flow and basic statements:
  - `GIMPLE_COND`
  - `GIMPLE_GOTO`
  - `GIMPLE_LABEL`
  - `GIMPLE_SWITCH`
  - `GIMPLE_RETURN`
  - `GIMPLE_NOP`
- Data/memory and call statements:
  - `GIMPLE_ASSIGN`
  - `GIMPLE_ASM`
  - `GIMPLE_CALL`
  - `GIMPLE_TRANSACTION`
- Scope and EH statements:
  - `GIMPLE_BIND`
  - `GIMPLE_CATCH`
  - `GIMPLE_EH_FILTER`
  - `GIMPLE_EH_MUST_NOT_THROW`
  - `GIMPLE_EH_ELSE`
  - `GIMPLE_RESX`
  - `GIMPLE_EH_DISPATCH`
  - `GIMPLE_TRY`
- SSA-related form:
  - `GIMPLE_PHI`
- OpenMP/OpenACC family:
  - `GIMPLE_OMP_*` variants including atomic load/store, for, task, target, teams, ordered, sections, scan, dispatch, interop, and more
- Miscellaneous newer forms:
  - `GIMPLE_PREDICT`
  - `GIMPLE_WITH_CLEANUP_EXPR`
  - `GIMPLE_ASSUME`

The `GSS_*` third argument is structurally important because it selects the backing tuple layout family used elsewhere.

## Control flow

There is no executable control flow in this file, but the declaration order is semantically significant. The comments explicitly state multiple ordering constraints:

- Do not rearrange codes between `GIMPLE_COND` and `GIMPLE_RETURN` because `gimple_has_ops`-style range checks depend on it.
- Do not rearrange codes between `GIMPLE_ASSIGN` and `GIMPLE_RETURN` because `GIMPLE_RANGE_CHECK` uses that range.
- Do not rearrange `GIMPLE_OMP_*` codes because `gimple_omp_subcode()` depends on their ordering.

The comments also document per-code operand conventions, such as:

- which operands are mandatory or optional
- acceptable tree categories (`is_gimple_operand`, `is_gimple_lvalue`, `is_gimple_call_addr`)
- when statements own nested `gimple_seq` bodies
- how OpenMP tuple forms correspond to source constructs

So while the file has no runtime branches, it controls generated tables and implicit range-based logic elsewhere.

## Dependencies

- Included by consumers that define `DEFGSCODE` differently to synthesize enums, names, structure mappings, or other tables.
- Semantically tied to GIMPLE accessor/layout definitions in `gimple.h`, `gsstruct.def`, and tuple classes.
- Documented operand rules depend on tree predicates and tuple accessor APIs defined elsewhere.

Within the listed set, `gimple.cc` is the clearest direct consumer.

## Integration points

- `gimple.cc` derives:
  - `gimple_code_name[]`
  - `gss_for_code_[]`
- Enum definitions in headers are typically generated from the same source.
- Switches in `gimple-walk.cc` and constructors in `gimple.cc` must remain aligned with the codes declared here.
- Comments in this file effectively serve as implementation contracts for operand count and statement semantics used across the middle end.

## Risks

- Reordering entries can break range-based predicates in subtle ways even if code still compiles.
- Adding a new `GIMPLE_*` code requires follow-up changes in tuple layout tables, walkers, constructors, pretty-printers, copiers, and semantic queries. This file alone is not enough.
- The comments encode invariants that are easy to violate during maintenance because they are not fully type-checked or mechanically enforced.
- Mismatching the declared `GSS_*` structure class with the actual tuple layout would cause downstream accessor and allocation logic to malfunction.

## Test/build signals

- This file has no direct tests.
- Build-time coverage is strong because many generated enums/tables depend on it; missing or malformed entries should fail compilation in multiple places.
- Runtime confidence comes indirectly from:
  - successful construction/allocation via `gimple.cc`
  - correct traversal in `gimple-walk.cc`
  - pretty-printing and selftests that validate a subset of statement kinds
- Ordering bugs are the most dangerous class here because they may compile cleanly but break range checks or structural assumptions at runtime.
