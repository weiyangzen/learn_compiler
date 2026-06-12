# Research: sources/gcc/gcc/m2/gm2-gcc/CDataTypes.def

## Purpose
`CDataTypes.def` is a small compatibility module that gives Modula-2 code names for C string pointer types. It exists to stabilize foreign-function interfaces without introducing richer type modeling.

## Important APIs/Data Structures
- Exported aliases: `CharStar` and `ConstCharStar`.
- Both are mapped directly to `SYSTEM.ADDRESS`.

## Control Flow
There is no runtime control flow. This file is purely a type bridge used at compile time.

## Dependencies
- Depends only on `SYSTEM.ADDRESS`.
- Used by `init.def`, `m2builtins.def`, and other C-bridge definition modules to describe `char *` arguments in a Modula-2-friendly way.

## Integration Points
- Shared FFI vocabulary for C entry points exposed to Modula-2.
- Helps keep multiple bridge modules consistent even though the representation is still untyped at runtime.

## Risks
- `ADDRESS` aliases do not preserve constness or pointee semantics at runtime.
- Callers can pass arbitrary addresses, so correctness depends on disciplined use rather than type safety.

## Test/Build Signals
- The file is trivial but foundational for cross-language interface consistency.
- Build errors would arise mainly from import/export mismatch rather than behavior inside the file.
