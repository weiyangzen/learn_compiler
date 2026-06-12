# Research: sources/gcc/gcc/ada/adadecode.c

## Purpose

`adadecode.c` decodes GNAT-encoded linker/debug symbol names back into human-readable Ada names and can also extract GNAT encoding suffixes. It is the C-side inverse of Ada name mangling described in `exp_dbug.ads`.

## Important APIs/data structures

- Exported functions:
  - `__gnat_decode(const char *coded_name, char *ada_name, int verbose)`
  - `get_encoding(const char *coded_name, char *encoding)`
- Internal helpers:
  - `add_verbose`
  - `has_prefix`
  - `has_suffix`
  - `ostrcpy`
- Internal state:
  - `static int verbose_info`, used to track whether `__gnat_decode` has already appended one verbose annotation.
- Embedded translation table in `__gnat_decode` mapping operator encodings like `Oadd`, `Oeq`, and `Oexpon` to quoted Ada operators.

## Control flow

`__gnat_decode` performs a staged normalization pipeline on a caller-provided output buffer:

- handle empty input early,
- detect `_ada_` library-level prefixes,
- strip triple-underscore type encodings by truncating at the first `___`,
- strip task-body markers (`TKB`, `B`) and body-nested markers (`X`, `Xb`, `Xn`),
- rewrite `TK__` to `__` to mark entities declared inside tasks,
- remove overload suffixes (`$nn` or `__nn`),
- remove trailing nested-subprogram numeric suffixes after a dot,
- rewrite all remaining `__` separators to `.`,
- translate encoded operator names using the local table,
- append verbose descriptors like `overloaded`, `library level`, `body nested`, `in task`, and `task body` if requested.

`get_encoding` is simpler:

- scan the encoded name,
- treat the first `___` as the start of the encoding suffix,
- convert subsequent triple underscores into `:` separators,
- copy the resulting suffix sequence into the output buffer.

## Dependencies

- Includes `runtime.h`, standard C headers `string.h`, `stdio.h`, `ctype.h`, and `adaint.h`.
- The comment notes `adaint.h` is included for the macro version of `xstrdup`, though this file's observable logic does not use it directly in the shown implementation.
- Depends on callers to provide sufficiently large output buffers; the header documents `strlen(coded_name) * 2 + 60` as a safe size.

## Integration points

- Used by GNAT runtime or tooling that needs readable Ada entity names from encoded symbols, especially debugging and traceback-style reporting.
- Shares its public interface with `adadecode.h`.
- Encodes policy compatibility with the Ada-side mangling rules referenced in comments (`exp_dbug.ads`).

## Risks

- `verbose_info` is file-static rather than stack-local. The implementation only appends a closing `)` when it sees `verbose_info == 1`, but it does not reset the flag at function entry, so repeated verbose calls can produce malformed formatting or stale state.
- The code assumes callers allocate enough output space; buffer management is manual and not bounds-checked.
- Suffix stripping relies on string-shape heuristics, so unexpected encodings could be partially mis-decoded rather than rejected.
- `ostrcpy` only handles overlapping copies in one direction (`s2 > s1`), which matches its current call sites but is not a general replacement for `memmove`.

## Test/build signals

- The source itself documents representative encoded-to-decoded examples in comments, which effectively act as informal test vectors.
- No standalone tests or asserts appear in the file.
- Build integration is straightforward C compilation into `adadecode.o`, referenced from `Makefile.rtl`'s `LIBGNAT_OBJS`.
