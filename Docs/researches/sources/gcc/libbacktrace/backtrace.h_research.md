# Research: sources/gcc/libbacktrace/backtrace.h

## Purpose
`backtrace.h` is the public C interface for `libbacktrace`. It defines the opaque state type, callback signatures, and exported functions that clients use to create library state, walk stacks, resolve PCs, print traces, and query symbol information.

## Important APIs/Data Structures
- Opaque type: `struct backtrace_state`.
- Callback typedefs:
  - `backtrace_error_callback`
  - `backtrace_full_callback`
  - `backtrace_simple_callback`
  - `backtrace_syminfo_callback`
- Public functions:
  - `backtrace_create_state`
  - `backtrace_full`
  - `backtrace_simple`
  - `backtrace_print`
  - `backtrace_pcinfo`
  - `backtrace_syminfo`
- Portability support for `uintptr_t` comes from `<stdint.h>` or fallback `"gstdint.h"`.

## Control Flow
- The header itself contains no runtime control flow, but it defines the library lifecycle expected by callers:
  - create a persistent `backtrace_state`
  - invoke one or more tracing or lookup functions with callbacks
  - receive either result callbacks or error callbacks, with specific contracts per API
- The documented contract says `backtrace_create_state` should generally be called once and its returned state reused thereafter because resources are cached and never freed.

## Dependencies
- Includes `<stddef.h>` and `<stdio.h>`, and conditionally includes `<stdint.h>` or `"gstdint.h"`.
- Uses `extern "C"` guards for C++ interoperability.
- Relies on implementation files elsewhere in the library to satisfy the declared APIs.

## Integration Points
- `backtrace.c`, `alloc.c`, `atomic.c`, `allocfail.c`, and `btest.c` all depend on the types or declarations in this header.
- Error semantics are standardized here, including the special `errnum == -1` cases for missing/unsupported debug info or missing symbol tables.
- The `threaded` argument on `backtrace_create_state` is the public entry point for enabling internal atomic/thread-safe behavior.

## Risks
- API consumers must keep the filename passed to `backtrace_create_state` in permanent storage if non-NULL; passing transient memory is unsafe.
- The absence of `backtrace_free_state` means misuse can lead to intentional process-lifetime retention of cached resources.
- Callback-provided filename and function strings may become invalid after the callback returns, which is easy for callers to mishandle.
- Several APIs require debug info or symbol tables; callers who assume metadata is always available may mis-handle valid `NULL`/zero results.

## Test/Build Signals
- `btest.c` exercises `backtrace_full`, `backtrace_simple`, `backtrace_pcinfo`, and `backtrace_syminfo`, making it the clearest API conformance signal for this header.
- `allocfail.c` validates that the error-callback contract remains sensible under allocation pressure.
- The header comments themselves encode important behavioral guarantees and limitations that the test suite implicitly depends on.
