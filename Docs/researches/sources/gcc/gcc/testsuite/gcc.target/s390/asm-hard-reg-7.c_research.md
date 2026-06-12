# Research: sources/gcc/gcc/testsuite/gcc.target/s390/asm-hard-reg-7.c

## Purpose
This negative compile-only s390 test validates diagnostics around s390 hard-register inline-asm
constraints; success means GCC rejects the translation unit with the expected error. The source
drives the backend through helper routines such as test.

## Important APIs/Data Structures
Defined functions: test. Standalone declarations/prototypes: __volatile__. File-scope state or
declarations include double x, long double y.

## Control Flow
Compilation is expected to stop before execution, so any control flow only exists to trigger the
targeted parser, semantic, or backend path. The translation unit defines 1 function(s), with
prominent entry points test.

## Dependencies
Build-time gating comes from directives such as { dg-options "-march=z13" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
Volatile objects or inline asm are used to pin backend behavior, which increases sensitivity to
calling convention and register allocator changes.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-march=z13" }; __asm__ __volatile__ (""
: "=r" (f0f2), "={f0}" (y)); /* { dg-error "multiple outputs to hard register: %f0" }; __asm__
__volatile__ ("" : "={f0}" (x), "=r" (f0f2)); /* { dg-error "multiple outputs to hard register: %f0"
}; __asm__ __volatile__ ("" : "={f2}" (x), "={f0}" (y)); /* { dg-error "multiple outputs to hard
register: %f2" }; __asm__ __volatile__ ("" : "=r" (f2), "={f0}" (y)); /* { dg-error "multiple
outputs to hard register: %f2" }; __asm__ __volatile__ ("" : "={f2}" (x), "=r" (f0f2)); /* { dg-
error "multiple outputs to hard register: %f2" }; __asm__ __volatile__ ("" :: "r" (f0f2), "{f0}"
(y)); /* { dg-error "multiple inputs to hard register: %f0" }. Expected diagnostics are part of the
pass criterion, making message stability relevant.
