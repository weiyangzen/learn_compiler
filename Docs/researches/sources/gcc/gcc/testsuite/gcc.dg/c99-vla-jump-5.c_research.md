# Research: sources/gcc/gcc/testsuite/gcc.dg/c99-vla-jump-5.c

## Purpose
Checks `switch` dispatch into blocks containing variably modified arrays, confirming that case selection is diagnosed as entering a forbidden VM scope under C99 pedantic mode.

## Important APIs/Data Structures
Defined functions: `f`. The important objects are block-scoped VLAs like `v`, `z`, and `w`, whose declarations define the scope boundary that `switch` dispatch is not allowed to cross.

## Control Flow
A single function enters a `switch` block that declares VLA objects before `case` labels. The front end builds the switch, notices that dispatch can land past VM declarations, and emits both the unexecuted-statement warning and the switch-into-scope errors.

## Dependencies
Primary DejaGnu controls: `dg-do compile, dg-options "-std=iso9899:1999 -pedantic-errors", dg-warning "statement will never be executed", dg-error "switch jumps into scope of identifier with variably modified type", dg-message "note: switch starts here" "note: starts" { target *-*-*, dg-message "note: '\[^\n'\]*' declared here" "note: declared" { target *-*-*`.

## Integration Points
Integrates directly with scope bookkeeping for variably modified entities in the C front end. The harness asserts not only the presence of the main error but also the note locations that explain where the switch began and where the VM object was declared.

## Risks
These tests are brittle to wording and scope-tracking changes: a refactor that alters when VM scope begins, or how notes are phrased, can fail the test even if the language rule is still enforced.

## Test/Build Signals
Compile-only test. Key options: `dg-options "-std=iso9899:1999 -pedantic-errors"`.
