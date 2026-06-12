# Research: sources/gcc/gcc/testsuite/c-c++-common/auto-init-8.c

## Purpose
Verify pattern initialization for array, union, and structure type automatic variables. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly.

## Important APIs and Data Structures
- Functions under test: `foo`.
- Named types or declarations that carry the scenario: `struct S`, `union U`.
- File-scope state worth noticing: `};`; `double result;`.

## Control Flow
Each function declares automatic objects whose types, sizes, or attributes matter. The interesting path is compiler lowering into `.DEFERRED_INIT` or related padding-clearing operations, with only minimal executable logic around the declarations.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `/* { dg-options "-ftrivial-auto-var-init=pattern -fdump-tree-gimple" } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/auto-init-8.c`, so exact source spelling and line placement are part of the contract.
- Post-compile validation inspects dumps or assembly through directives like `/* { dg-final { scan-tree-dump "temp1 = .DEFERRED_INIT \\(12, 1, \&\"temp1\"" "gimple" } } */`; `/* { dg-final { scan-tree-dump "temp2 = .DEFERRED_INIT \\(24, 1, \&\"temp2\"" "gimple" } } */`; `/* { dg-final { scan-tree-dump "temp3 = .DEFERRED_INIT \\(28, 1, \&\"temp3\"" "gimple" } } */`.

## Risks
- The main risk is semantic drift between the test's narrow expectation and later compiler changes that preserve user-visible behavior but alter internal form.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `/* { dg-options "-ftrivial-auto-var-init=pattern -fdump-tree-gimple" } */`.
- Dump/assembly scan signals: `/* { dg-final { scan-tree-dump "temp1 = .DEFERRED_INIT \\(12, 1, \&\"temp1\"" "gimple" } } */`; `/* { dg-final { scan-tree-dump "temp2 = .DEFERRED_INIT \\(24, 1, \&\"temp2\"" "gimple" } } */`; `/* { dg-final { scan-tree-dump "temp3 = .DEFERRED_INIT \\(28, 1, \&\"temp3\"" "gimple" } } */`; `/* { dg-final { scan-tree-dump "temp4 = .DEFERRED_INIT \\((8|5), 1, \&\"temp4\"" "gimple" } } */`.
