# Research: sources/gcc/include/environ.h

## Purpose
This header provides a portable declaration path for the process environment variable `environ`, with a special workaround for Apple platforms where direct `environ` access is not usable from shared libraries.

## Important APIs/data structures
The entire interface is preprocessor-based. On `__APPLE__`, it includes `<crt_externs.h>` and defines `environ` as `(*_NSGetEnviron ())`. On other platforms, if `environ` is not already declared, it declares `extern char **environ;`. The include guard logic is centered on `HAVE_ENVIRON_DECL`.

## Control flow
There is no runtime algorithm beyond the Apple indirection. Compile-time branching chooses whether `environ` is a macro alias to `_NSGetEnviron()` dereference or a normal external variable declaration. Re-inclusion is prevented by defining `HAVE_ENVIRON_DECL`.

## Dependencies
The Apple path depends on `_NSGetEnviron` from `<crt_externs.h>`. Non-Apple builds depend on the platform exposing `environ` as a compatible `char **`. The header also assumes build systems may predefine `HAVE_ENVIRON_DECL`.

## Integration points
This is an adapter header intended for low-level utility code, especially shared-library code such as GCC's `liblto_plugin`, where direct use of `environ` may fail on macOS. It allows other headers and C files to refer to `environ` uniformly without littering platform checks through the codebase.

## Risks
Because it rewrites `environ` as a macro on Apple, code taking the address of `environ` or expecting a plain variable can behave differently. It also relies on build-system coordination around `HAVE_ENVIRON_DECL`; conflicting prior declarations or macro definitions can still create odd compile environments. The header is intentionally minimal, so it offers no namespace insulation beyond the single macro guard.

## Test/build signals
The main signal is portability rather than behavior: successful compilation on Apple shared-library targets is the key requirement. Useful validation would include preprocessing tests on Apple and non-Apple configurations and link/build checks for code that reads environment variables from shared-library contexts.
