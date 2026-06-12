# Research: sources/gcc/gcc/testsuite/obj-c++.dg/warn6.mm

## Purpose
This file is a minimal Objective-C++ warning test for PR `c++/17212`. Its purpose is to ensure that compiling in Objective-C++ mode preserves the expected behavior of format-string warnings, specifically allowing an empty format string when `-Wno-format-zero-length` is supplied.

## Important APIs/Data Structures
The only function is `void f()`, which calls `__builtin_printf("")`. The test uses the compiler builtin rather than a library declaration so it can exercise GCC’s internal format checking directly, without depending on system headers.

There are no custom data structures. The only relevant API surface is GCC’s recognition of `__builtin_printf` as a format-checked builtin.

## Control Flow
Control flow is trivial: `f()` makes one call and returns. The substantive behavior happens entirely at compile time when GCC decides whether the empty string should produce a format warning.

Because there is no `main()` and no DejaGnu execution directive, runtime never matters. The file is effectively a single semantic probe.

## Dependencies
The test depends on `// { dg-options "-Wformat -Wno-format-zero-length" }`. Those options enable format diagnostics in general while explicitly suppressing the empty-format-string subcategory that previously regressed.

It also depends on GCC builtin handling for `__builtin_printf`. No Foundation, CoreFoundation, or Objective-C runtime types are required.

## Integration Points
The integration point is the format-checking logic shared by the C-family front ends, exercised under Objective-C++ mode. This ensures Objective-C++ does not diverge from C++ or C in how builtin format calls are classified and warned.

Because the case is so small, it functions as a precise tripwire: if the warning suppression is ignored in Objective-C++ mode, this file would start failing immediately.

## Risks
The test is intentionally narrow and would not catch broader formatting issues, only the empty-string case. It also assumes `__builtin_printf` remains recognized with the same warning behavior across target configurations.

There is no explicit `dg-warning` or `dg-bogus` marker in the file, so the expected success criterion is “compiles cleanly with these options.” That makes silent behavior changes outside diagnostics hard to detect, but that is appropriate for this regression’s scope.

## Test/Build Signals
The `dg-options` line is the main build signal: it encodes both the warning family under test and the suppression that should keep the source accepted. The PR comment ties it to a historical C++ bug and indicates that Objective-C++ mode should match the fixed behavior.

The absence of `dg-do run` or `dg-do link` implies default compile-only validation. A failure would most likely appear as an unexpected warning promoted to failure by the testsuite harness.
