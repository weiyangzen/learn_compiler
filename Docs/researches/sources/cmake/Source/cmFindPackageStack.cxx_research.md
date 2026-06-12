# Research: sources/cmake/Source/cmFindPackageStack.cxx

## Purpose
Instantiates the `cmConstStack<cmFindPackageCall, cmFindPackageStack>` template for the package-call stack used by `find_package()` tracking.

## Important APIs/Data Structures
- Defines `cmFindPackageStack_cxx` before including the header to control extern-template behavior.
- Includes `cmConstStack.tcc` and emits the concrete template instantiation for `cmFindPackageCall`.

## Control Flow
- There is no runtime logic in this file.
- Its only job is to place the template implementation in one translation unit so other users can include the header without duplicating code generation.

## Dependencies
- Depends on [cmFindPackageStack.h](/home/sansha-2/Github/learn_compiler/sources/cmake/Source/cmFindPackageStack.h:1).
- Pulls in the generic persistent stack implementation from `cmConstStack.tcc`.

## Integration Points
- Supports any code that stores or propagates nested `find_package()` call context with value semantics.
- Reduces compile-time and link-time duplication by centralizing the template instantiation.

## Risks
- Low runtime risk, but mismatches between the header's `extern template` declaration and this instantiation would cause duplicate symbols or missing symbols.
- Any ABI change to `cmFindPackageCall` or `cmConstStack` requires this TU to be rebuilt consistently.

## Test/Build Signals
- Primary signal is successful compilation and linking of consumers of `cmFindPackageStack`.
- There are no direct tests to write here beyond integration coverage of stack users.
