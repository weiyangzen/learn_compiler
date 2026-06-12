# Research: sources/gcc/gcc/testsuite/gm2/pim/fail/bad.def

## Purpose
Defines the Modula-2 interface `bad.def` for its testsuite scenario. The file fixes the exported contract that companion modules, C stubs, or C++ harnesses compile against.

## Important APIs/Data Structures
The definition module is intentionally tiny and mainly exists to fix a compile-time interface boundary.

## Control Flow
The file contains no executable statements; its role is to constrain compile-time name resolution and interface checking.

## Dependencies
Testsuite mode inferred from path: `fail`. The module also depends on a matching implementation, client, or foreign stub elsewhere in the same testcase family.

## Integration Points
The definition module is the main integration seam for GM2 tests: importer modules, generated code, and optional C/C++ stubs must agree with its exported names and data shapes.

## Risks
Many GM2 files are interface-only, so they verify contract shape more than deep runtime behavior. Negative tests are sensitive to exact parser or semantic diagnostics and can become brittle if error wording or recovery strategy changes. Opaque or small interface modules can miss mismatches that only appear in richer implementation modules.

## Test/Build Signals
Testsuite mode inferred from path: `fail`. Compile, link, or runtime acceptance is driven by whichever GM2 harness imports this definition module.
