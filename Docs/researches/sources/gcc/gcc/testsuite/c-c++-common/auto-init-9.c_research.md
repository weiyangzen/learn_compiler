# Research: sources/gcc/gcc/testsuite/c-c++-common/auto-init-9.c

## Purpose
Verify the variable attribute "uninitialized". The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is attribute handling rather than ordinary program behavior.

## Important APIs and Data Structures
- Functions under test: `foo`.
- Attribute-related surface: `__attribute__`.

## Control Flow
Each function declares automatic objects whose types, sizes, or attributes matter. The interesting path is compiler lowering into `.DEFERRED_INIT` or related padding-clearing operations, with only minimal executable logic around the declarations.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `/* { dg-options "-ftrivial-auto-var-init=zero -fdump-tree-gimple" } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/auto-init-9.c`, so exact source spelling and line placement are part of the contract.
- Post-compile validation inspects dumps or assembly through directives like `/* { dg-final { scan-tree-dump "temp1 = .DEFERRED_INIT \\(2, 2, \&\"temp1\"" "gimple" } } */`; `/* { dg-final { scan-tree-dump-not "temp2 = .DEFERRED_INIT \\(8, 2, \&\"temp2\"" "gimple" } } */`.
- Front-end integration is expressed through expected diagnostics attached to specific statements: `extern void bar (char, long long *) __attribute__ ((uninitialized)); /* { dg-warning "'uninitialized' attribute ignored because" "is not a variable" } */`; `extern int __attribute__ ((uninitialized)) boo1; /* { dg-warning "'uninitialized' attribute ignored because 'boo1' is not a local variable" } */`; `static int __attribute__ ((uninitialized)) boo2; /* { dg-warning "'uninitialized' attribute ignored because 'boo2' is not a local variable" } */`.

## Risks
- Diagnostic wording and source line stability are brittle; front-end message changes can break the test without changing semantics.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `/* { dg-options "-ftrivial-auto-var-init=zero -fdump-tree-gimple" } */`.
- Diagnostic expectations: `extern void bar (char, long long *) __attribute__ ((uninitialized)); /* { dg-warning "'uninitialized' attribute ignored because" "is not a variable" } */`; `extern int __attribute__ ((uninitialized)) boo1; /* { dg-warning "'uninitialized' attribute ignored because 'boo1' is not a local variable" } */`; `static int __attribute__ ((uninitialized)) boo2; /* { dg-warning "'uninitialized' attribute ignored because 'boo2' is not a local variable" } */`; `static int __attribute__ ((uninitialized)) boo3; /* { dg-warning "'uninitialized' attribute ignored because 'boo3' is not a local variable" } */`.
- Dump/assembly scan signals: `/* { dg-final { scan-tree-dump "temp1 = .DEFERRED_INIT \\(2, 2, \&\"temp1\"" "gimple" } } */`; `/* { dg-final { scan-tree-dump-not "temp2 = .DEFERRED_INIT \\(8, 2, \&\"temp2\"" "gimple" } } */`.
