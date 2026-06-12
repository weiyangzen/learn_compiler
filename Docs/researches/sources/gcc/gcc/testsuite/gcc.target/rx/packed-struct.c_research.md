# Research: sources/gcc/gcc/testsuite/gcc.target/rx/packed-struct.c

## Purpose
This negative compile-only RX test validates diagnostics around RX packed data layout or access;
success means GCC rejects the translation unit with the expected error.

## Important APIs/Data Structures
File-scope state or declarations include int i, char c, struct unpacked uuuu, struct packed ppppp.

## Control Flow
Compilation is expected to stop before execution, so any control flow only exists to trigger the
targeted parser, semantic, or backend path.

## Dependencies
The file has no explicit includes; its primary dependency is the GCC testsuite harness and the named
target backend.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the RX backend and relies on target
command-line options embedded in the source.

## Risks
The main risk is accidental overfitting to one backend implementation detail while broader target
semantics evolve.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; }; /* { dg-error "unpacked structure/union inside a
packed struct" "XFAILed until patch for generic GCC structure layout code is accepted" { xfail
rx-*-* } }. Expected diagnostics are part of the pass criterion, making message stability relevant.
