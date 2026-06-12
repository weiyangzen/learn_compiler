# Research: sources/gcc/libcpp/include/label-text.h

## Purpose
`label-text.h` defines a tiny move-only ownership wrapper for diagnostic label strings. It standardizes how `range_label::get_text` returns either borrowed or owned NUL-terminated text to diagnostic rendering code.

## Important APIs/Data Structures
- `label_text` stores two fields: `char *m_buffer` and `bool m_owned`.
- Factory helpers `borrow` and `take` make ownership explicit at construction time.
- The destructor frees `m_buffer` only when `m_owned` is true.
- The class supports move construction and move assignment, deletes copy operations, and exposes `get()`, `is_owner()`, and `release()`.

## Control Flow
- Producer code creates `label_text` through `borrow` for stable strings or `take` for heap-allocated buffers.
- Consumers move the value around without copying and can inspect the underlying pointer through `get()`.
- Destruction is the ownership boundary: owned buffers are freed automatically; borrowed buffers are left untouched.
- `release()` clears the pointer and ownership bit, and is used by move operations to prevent double-free.

## Dependencies
- The header has no includes of its own, but it assumes `NULL`, `free`, and `char` support are available through prior includes in translation units that consume it.
- Its main conceptual dependency is `range_label` in `rich-location.h`, which uses `label_text` as the return type for deferred label generation.

## Integration Points
- `rich-location.h` includes this header directly, so all diagnostic range labeling flows through `label_text`.
- Any frontend-defined `range_label` subclass must obey the ownership contract defined here when returning localized label text.

## Risks
- The class intentionally uses raw `char *` plus manual ownership; incorrect use of `borrow` versus `take` would produce leaks or invalid frees.
- There is no copy support, which is correct for ownership, but callers must be prepared for move-only semantics.
- `borrow` uses `const_cast<char *>`, so the type system does not enforce immutability of borrowed storage.

## Test/Build Signals
- The implementation is small enough that compiler enforcement is the main signal: deleted copy operations and move support catch misuse early.
- There are no assertions or tests in the file; correctness depends on callers following the ownership protocol.
