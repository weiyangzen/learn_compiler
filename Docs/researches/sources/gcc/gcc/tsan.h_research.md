# Research: sources/gcc/gcc/tsan.h

## Purpose
This header is the minimal public interface for the GCC ThreadSanitizer frontend in the middle end. It exists mainly so other compilation stages can trigger end-of-file ThreadSanitizer setup without depending on the implementation file.

## Important APIs/Data Structures
The only exported API is `extern void tsan_finish_file (void);`. There are no local data structures, enums, or helper classes in the header.

## Control Flow
The header itself has no control flow. The declared hook is called after per-function instrumentation work is done so the implementation can emit the translation-unit level `__tsan_init` constructor.

## Dependencies
Dependencies are intentionally minimal: only the include guard `TREE_TSAN` and the declaration. This keeps the header cheap to include from other GCC components.

## Integration Points
`tsan_finish_file` is the integration point between translation-unit finalization and the sanitizer runtime setup emitted by `tsan.cc`. Any driver or frontend code that enables ThreadSanitizer can include this header and request file-level runtime initialization.

## Risks
Because the interface is tiny, the main risk is semantic rather than structural: callers must invoke it at the correct phase, after sanitizer builtins are available and before output finalization. Omitting the call would leave instrumented functions without runtime initialization.

## Test/Build Signals
The main signal is linkable compilation when ThreadSanitizer is enabled. Runtime startup failures or missing `__tsan_init` behavior would point back to incorrect use of this interface rather than the header itself.
