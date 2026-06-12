# Research: sources/gcc/gcc/is-a.h

## Purpose
`is-a.h` provides GCC's generic runtime-checked downcast facility for pointer-like type hierarchies and related non-inheritance relationships. It standardizes the pattern for asking whether a base pointer actually denotes a more specific type and then converting it safely, while intentionally forcing compile-time failures when the relationship has not been declared.

## Important APIs/Data Structures
- Helper base templates:
  - `reinterpret_is_a_helper<T>`: default cast via `reinterpret_cast`.
  - `static_is_a_helper<T>`: safer cast via `static_cast`.
- Primary customization point:
  - `template <typename T> struct is_a_helper`
  - Default behavior inherits casting support but leaves `test` undefined unless specialized.
- Const forwarding specialization:
  - `is_a_helper<const T *>` delegates `cast` and `test` to `is_a_helper<T *>`.
- Public query/conversion APIs:
  - `is_a<T>(U *p)`
  - `safe_is_a<T>(U *p)`
  - `as_a<T>(U *p)`
  - `safe_as_a<T>(U *p)`
  - `dyn_cast<T>(U *p)`
  - `safe_dyn_cast<T>(U *p)`

## Control Flow
The core control flow is entirely template-driven:
1. A caller invokes one of the public helpers with a source pointer `U *`.
2. The helper dispatches to `is_a_helper<T>::test(p)` to decide whether the conversion is valid.
3. For `as_a` and `safe_as_a`, `gcc_checking_assert` enforces the relationship before returning `is_a_helper<T>::cast(p)`.
4. For `dyn_cast` and `safe_dyn_cast`, the conversion is conditional: a failed test yields `NULL` instead of asserting.
5. If no `is_a_helper` specialization exists for the relationship, the build fails instead of silently accepting an unknown cast path.

## Dependencies
- Relies on GCC assertion support through `gcc_checking_assert`.
- Assumes pointer-based type relationships and template specializations are defined by the surrounding codebase.
- Does not include heavy headers itself; it is designed as a lightweight generic facility that other headers can include broadly.

## Integration Points
- Used across GCC subsystems to replace ad hoc predicate-plus-cast pairs with a single typed interface.
- Supports both normal C++ inheritance and GCC-specific tagged relationships by allowing either a simple helper specialization or explicit `test`/`cast` specializations.
- The const specialization makes it easy to integrate with APIs that expose read-only views without duplicating relationship logic.
- Because `dyn_cast` returns null on mismatch, it integrates naturally with control-flow patterns that combine filtering and binding in one step.

## Risks
- The default `reinterpret_is_a_helper` is permissive for casting; if a specialization forgets to override `cast` when reinterpretation is unsafe, runtime memory corruption is possible.
- `as_a` and `safe_as_a` depend on checking-enabled assertions for protection; in non-checking builds, logical misuse can still pass through if `test` is wrong.
- Relationship coverage is decentralized. Missing or inconsistent `is_a_helper` specializations surface as template errors that can be difficult to interpret without familiarity with this facility.
- This header solves pointer conversions only; misuse with values or unrelated ownership semantics is outside its safety model.

## Test/Build Signals
- A missing relationship is intentionally signaled at build time by undefined `is_a_helper<...>::test` instantiations.
- Debug/checking builds provide stronger runtime validation through `gcc_checking_assert` in `as_a` and `safe_as_a`.
- Correct use tends to simplify call sites and reduce duplicate predicate/cast logic, so downstream compile errors after refactoring often indicate incomplete specialization coverage rather than local syntax problems.
