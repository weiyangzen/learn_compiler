# Research: sources/gcc/gcc/diagnostics/changes.h

## Purpose
Declares the public diagnostics-side abstraction for accumulating fix-it edits as an atomic patch set. It exposes the small API used by the rest of the diagnostics subsystem without leaking the line-by-line implementation details from `changes.cc`.

## Important APIs/Data Structures
The main type is `diagnostics::changes::change_set`. Public entry points are the constructor `change_set(file_cache &)`, `valid_p`, `add_fixits`, `get_content`, `get_effective_column`, `generate_diff`, and `print_diff`. Internally it stores the source `file_cache`, a validity bit, and a tree of `changed_file` objects.

## Control Flow
Callers create a `change_set`, feed it one or more `rich_location` objects through `add_fixits`, then either query edited file text or emit a unified diff. The atomicity contract is central: once any fix-it application fails or a `rich_location` is marked impossible, `m_valid` flips false and all output APIs become inert/`NULL`.

## Dependencies
Depends on `typed-splay-tree.h`, forward-declared `fixit_hint`, `rich_location`, `pretty_printer`, and `diagnostics/file-cache.h` through the constructor and accessors.

## Integration Points
Used from `diagnostics::context` as the sink for auto-applicable fix-its after diagnostics are reported. Selftests also depend on `get_effective_column` and `generate_diff` to validate edit tracking.

## Risks
The header documents behavior that is stricter than generic patch application: edits are atomic, coordinates are interpreted relative to original parsed source, and later edits rely on internal column-rewriting logic. Callers that assume partial success or mutable filenames will break the contract.

## Test/Build Signals
No direct code here, but comments explicitly describe invariants that are exercised by `changes.cc` selftests. The separation between this small API and the large implementation file suggests it is intended as a stable diagnostics-internal interface.
