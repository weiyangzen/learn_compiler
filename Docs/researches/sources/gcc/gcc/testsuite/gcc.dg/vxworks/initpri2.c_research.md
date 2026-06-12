# Research: sources/gcc/gcc/testsuite/gcc.dg/vxworks/initpri2.c

## Purpose
This compile-only GCC testsuite case acts as a focused regression test for one GCC parser, warning, or optimizer edge case. On VxWorks, in kernel mode, there is no support for .ctors/.dtors.

## Important APIs/Data Structures
- Named functions in the file include `c1`, `d1`; they are small by design and mostly serve as harness entry points for one regression scenario each.
- `c1` is a small harness helper for this file's regression scenario.
- `d1` is a small harness helper for this file's regression scenario.

## Control Flow
Control flow is intentionally shallow: each helper isolates one condition or call pattern so failures map back to a single compiler behavior.

## Dependencies
- No external headers are required; the test mostly depends on builtin GCC syntax, target hooks, or forward declarations.
- Harness gating includes target/support checks such as `{ dg-do compile { target vxworks_kernel } }`; `{ dg-skip-if "vxworks7 SR06x0 now uses .init_array" { *-*-vxworks7r* } }`.
- Compiler features under test include `GCC attributes`.

## Integration Points
- The file plugs into the standard GCC testsuite harness and encodes its acceptance criteria directly in DejaGnu directives and inline annotations.

## Risks
- It is optimization-shape-sensitive: harmless scheduling, folding, or dump-format changes can invalidate the test without changing user-visible semantics.
- Target gating is nontrivial, so backend feature drift or unsupported runtime combinations may move this test between active, skipped, and xfailed states.

## Test/Build Signals
- `{ dg-do compile { target vxworks_kernel } }`
- `{ dg-final { scan-assembler-not "\.ctors" } }`; `{ dg-final { scan-assembler-not "\.dtors" } }`
