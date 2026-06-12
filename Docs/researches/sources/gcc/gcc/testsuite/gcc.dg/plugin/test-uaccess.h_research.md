# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/test-uaccess.h

## Purpose
- This header supplies the minimal user-access annotations and copy helper declarations needed by neighboring plugin analyzer tests. Its purpose is to let those tests model Linux-style taint entry and exit points without importing full kernel headers.

## Important APIs/Data Structures
- `__user` marks user-space pointers so taint-oriented analyzer tests can model kernel-style copy boundaries.
- `copy_from_user` is declared as the ingress API for attacker-controlled data; analyzer tests use calls to it as taint sources.
- `copy_to_user` is declared as the egress API when tests need to send computed values back to user space.

## Control Flow
- There is no executable control flow in the header itself; it only contributes declarations consumed by compile-only analyzer tests.

## Dependencies
- The file is mostly self-contained and relies on GCC builtins, standard syntax, or forward declarations rather than large local includes.

## Integration Points
- Its integration point is purely through inclusion: neighboring analyzer tests include it to share the same taint-source and taint-sink declarations.

## Risks
- The main risk is brittleness: minimal tests often depend on exact diagnostics, exact dump shapes, or exact pass ordering rather than broad language behavior alone.

## Test/Build Signals
- No DejaGnu directives were found near the top of the file, so build/test intent must be inferred from the source body alone.
