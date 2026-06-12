# Research: sources/gcc/libcpp/system.h

## Purpose
`system.h` is libcpp’s portability umbrella header. It centralizes host-system includes, unlocks faster stdio variants, normalizes missing declarations and constants, imports libiberty/GCC utility headers, and defines project-wide safety/assertion/poisoning macros used across libcpp sources.

## Important APIs/data structures
- Include policy and portability gates based on configure macros such as `HAVE_STDDEF_H`, `HAVE_DECL_*`, `TIME_WITH_SYS_TIME`, and `ENABLE_NLS`.
- Unlocked stdio remapping: macro overrides for `fopen`, `fdopen`, `freopen`, `putc`, `getc`, `fread`, `fwrite`, `fprintf`, and related prototypes when declarations are missing.
- Generic helpers: `MIN`, `MAX`, `INTTYPE_MINIMUM`, `INTTYPE_MAXIMUM`, `offsetof`, fallback `__builtin_expect`, and file-type predicates like `S_ISREG`, `S_ISDIR`, `S_ISSOCK`.
- Internationalization wrappers: `_` and `N_`.
- GCC-specific diagnostics helpers: `fancy_abort`, `abort()` remap, `gcc_assert`, `gcc_checking_assert`, and `ATTR_LIKELY`.
- Include of other project infrastructure: `filenames.h`, `libiberty.h`, `safe-ctype.h`.

## Control flow
This header has no runtime control flow, but its preprocessor control flow is extensive. It conditionally selects host includes, rewrites standard I/O names to unlocked variants when the platform supports them, provides fallback extern declarations when configure detected missing prototypes, defines replacement constants and macros when libc or headers lack them, then enables GCC-specific assertion and identifier-poisoning behavior for supported compiler versions.

## Dependencies
- Generated/configured macros from `config.h` must be visible before inclusion.
- Pulls in numerous system headers and GCC support headers, notably `filenames.h`, `libiberty.h`, and `safe-ctype.h`.
- Assumes `ATTRIBUTE_NORETURN`, `GCC_VERSION`, `ENABLE_ASSERT_CHECKING`, and `CHECKING_P` are already defined by the surrounding GCC build environment.

## Integration points
- Included by most libcpp implementation files as the canonical environment setup header.
- Its macro redefinitions directly affect file I/O, assertion behavior, error termination, and forbidden API use across the translation unit.
- Identifier poisoning (`malloc`, `realloc`, `calloc`, `strdup`, legacy libiberty macros, `bcopy`/`bzero`/`bcmp`/`rindex`) enforces project coding conventions at compile time.

## Risks
- Because it rewrites standard APIs with macros, include order matters; unexpected prior declarations or third-party headers can interact badly with these substitutions.
- The unlocked stdio remapping assumes a single-threaded compiler model. Reuse in multithreaded contexts would be unsafe.
- The `abort()` macro replacement changes debugging behavior by routing to `fancy_abort` instead of a normal libc abort/coredump path.
- Broad preprocessor poisoning is useful for hygiene but can break external code or local experiments if this header is reused outside GCC’s intended environment.

## Test/build signals
- Primary signal is successful cross-platform compilation under the GCC configure matrix.
- Misconfigured hosts usually surface as missing declarations, macro conflicts, or incorrect configure probes rather than runtime test failures.
- Assertion and poisoning behavior provide build-time enforcement signals for invariants and forbidden APIs.
