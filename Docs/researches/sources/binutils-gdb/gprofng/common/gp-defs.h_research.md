# Research: sources/binutils-gdb/gprofng/common/gp-defs.h

Source group: `group-000455-1f0e3777e712`
Grouped report: `Docs/researches/groups/group-000455-1f0e3777e712_research.md`

## `sources/binutils-gdb/gprofng/common/gp-defs.h`

- Purpose: common compile-time platform definitions for architecture, word size, fallthrough annotation, and a few libc compatibility shims.
- Important symbols/config: `ARCH(x)` and `WSIZE(x)` are token-pasting predicates intentionally designed to fail at compile time for unknown arguments. `ARCH_SPARC`, `ARCH_Intel`, `ARCH_Aarch64`, or `ARCH_RISCV` are set from compiler predefined macros; `WSIZE_32`/`WSIZE_64` are derived similarly. `ATTRIBUTE_FALLTHROUGH` is defined from `GCC_VERSION` when available. Musl builds get `ino64_t`, `off64_t`, and `fpos64_t` aliases.
- Dependencies: assumes predefined compiler architecture macros and a `GCC_VERSION` macro supplied elsewhere. The musl aliases depend on `__MUSL_LIBC`.
- Integration role: centralizes platform-selection macros so the rest of `gprofng` can write `ARCH(Intel)` or `WSIZE(64)` checks without duplicating preprocessor logic.
- Risks and study notes: the token-paste predicate style is deliberate but opaque if you have not seen it before. Unsupported architectures hard-fail with `#error`, so portability additions must start here. `ATTRIBUTE_FALLTHROUGH` behavior depends on `GCC_VERSION` being defined consistently; otherwise the fallback is a no-op.
