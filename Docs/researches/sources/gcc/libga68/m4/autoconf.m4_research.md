# Research: sources/gcc/libga68/m4/autoconf.m4

## Purpose
This file adds minimal Autoconf language support for Algol 68 so GCC’s build machinery can discover and drive the `ga68` compiler during `libga68` configuration.

## Important APIs/Data Structures
The main interfaces are M4/Autoconf macros: `AC_LANG_DEFINE([Algol 68], ...)`, `AC_LANG_PROGRAM(Algol 68)`, `_AC_LANG_IO_PROGRAM(Algol 68)`, `AC_LANG_BOOL_COMPILE_TRY(Algol 68)`, `AC_LANG_INT_SAVE(Algol 68)`, `AC_LANG_COMPILER(Algol 68)`, and `AC_PROG_A68`. The implicit “data structure” is Autoconf’s language state (`ac_ext`, `ac_compile`, `ac_link`, tool variables, and cached compiler properties).

## Control Flow
The file first teaches Autoconf how to emit Algol 68 source and invoke the compiler/linker. It then provides minimal program templates for compile, link, I/O, and integer-save tests. `AC_PROG_A68` finally searches for `ga68`, logs version information, derives executable/object suffixes, and sets a default `A68FLAGS="-g -O2"`.

## Dependencies
It depends on standard Autoconf internals and on a working `ga68` executable in either target-prefixed or unprefixed form.

## Integration Points
`configure.ac` calls `AC_PROG_A68`, and all later Algol 68 configure tests rely on these macro definitions. Without this file, `libga68` could not participate cleanly in GCC’s configure framework as a language-aware runtime.

## Risks
This is intentionally minimal support: many generic Autoconf language macros are stubbed to trivial programs, so deeper semantic probes would not work without extension. The generated test snippets also assume the Algol 68 prelude provides routines like `fcreate`, `fclose`, and `perror`.

## Test/Build Signals
Positive signals are `configure` finding `ga68`, logging its version, and successfully compiling/linking generated `.a68` probes. Failures will show up early as missing tool detection or broken Algol 68 compile/link commands in `config.log`.
