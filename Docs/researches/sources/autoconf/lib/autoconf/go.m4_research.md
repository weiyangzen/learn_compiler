# Research: sources/autoconf/lib/autoconf/go.m4

## Purpose
This file adds Go support to Autoconf. It registers Go as an `AC_LANG` target, teaches the generic probe framework how to emit Go test programs, and provides compiler discovery centered on `gccgo` rather than the standard `go` command.

## Important APIs/data structures
- `AC_LANG_DEFINE([Go], [go], [GO], [GOC], [], ...)` registers the language, its cache prefix, its environment prefix, and the compiler variable Autoconf should drive.
- `AC_LANG_PROGRAM(Go)` emits a complete `package main` test file with optional import/declaration prologue and a `main` body.
- `_AC_LANG_IO_PROGRAM(Go)` emits a Go program that writes `conftest.out`, which is the contract generic executable probes use to verify that produced binaries can run.
- `AC_LANG_CALL(Go)`, `AC_LANG_FUNC_LINK_TRY(Go)`, `AC_LANG_BOOL_COMPILE_TRY(Go)`, and `AC_LANG_INT_SAVE(Go)` are the Go specializations for generic call, symbol-link, compile-time boolean, and runtime integer-save probes.
- `AC_LANG_COMPILER(Go)` and `AC_PROG_GO` establish `GOC`, `GOFLAGS`, and the Go compile/link commands used by later checks.

## Control flow
The file is entered when a configure script selects `AC_LANG(Go)` or the obsolete `AC_LANG_GO` alias. `AC_LANG_DEFINE` wires Go into the shared language dispatcher from `lang.m4`, so generic macros start using Go-specific source generation and command templates.

Compiler setup flows through `AC_LANG_COMPILER(Go)` into `AC_PROG_GO`. That macro pushes the Go language, exposes `GOC` as an overridable argument variable, searches for `gccgo`, logs version details, initializes linker flags, then forces `_AC_COMPILER_EXEEXT` and `_AC_COMPILER_OBJEXT` so later tests know what output suffixes to expect.

Feature probes then reuse the Go overrides. Link tests wrap target symbols in valid Go syntax, compile-time truth tests encode expressions into array bounds, runtime integer tests emit code that writes a decimal result into `conftest.val`, and executability tests use `_AC_LANG_IO_PROGRAM(Go)` to create an observable file.

## Dependencies
- `sources/autoconf/lib/autoconf/lang.m4` for `AC_LANG_DEFINE`, language stack management, and the generic compiler/executable suffix machinery.
- Core probe helpers such as `AC_CHECK_TOOLS`, `AC_ARG_VAR`, `_AC_COMPILER_EXEEXT`, `_AC_COMPILER_OBJEXT`, and logging helpers defined elsewhere in Autoconf.
- External dependency on a working `gccgo` toolchain; the file explicitly does not support `go build`.

## Integration points
- Consumed by `configure.ac` files that switch to Go for feature detection.
- Supplies the Go specializations that generic Autoconf macros call through language dispatch.
- Exposes `GOC` and `GOFLAGS` to downstream configure logic and generated makefiles.

## Risks
- Toolchain coverage is narrow. Projects relying on the mainstream Go toolchain will not be served by this module.
- The probe snippets depend on exact `gccgo` command-line behavior and on Autoconf’s file-based runtime conventions; changes in either can break many checks at once.
- `AC_LANG_INT_SAVE(Go)` and the boolean compile probe embed subtle Go syntax rules, so small mistakes here would cause widespread false negatives for Go-based tests.

## Test/build signals
- Successful runs set `GOC`, log compiler version information, and compute `EXEEXT` and `OBJEXT`.
- Positive runtime signals include creation of `conftest.out` and `conftest.val` by emitted Go probes.
- Failure to find `gccgo` or compile a trivial Go source blocks all later Go-language configure tests.
