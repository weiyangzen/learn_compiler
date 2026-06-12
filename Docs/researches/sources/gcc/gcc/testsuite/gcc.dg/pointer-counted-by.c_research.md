# Research: sources/gcc/gcc/testsuite/gcc.dg/pointer-counted-by.c

## Purpose
- This file is a front-end attribute test for pointer-field `counted_by` handling. Its purpose is to prove one acceptance or rejection rule for the attribute by encoding the rule directly in declarations and attached diagnostics.

## Important APIs/Data Structures
- The `counted_by` attribute is the primary API surface; the test checks where GCC accepts it and where it emits structural diagnostics.
- The file uses small structs and sometimes unions or typedefs to vary the referenced count field, pointee kind, and flexible-array interaction.
- Inline diagnostics on individual declarations are part of the contract, not comments: each annotated field encodes one acceptance or rejection rule.

## Control Flow
- There is effectively no runtime flow; the file is a sequence of declarations that the front end validates as it parses each struct or field declaration.
- Each declaration either establishes a valid `counted_by` relationship or triggers the attached error at the declaration site, so parse-time semantic analysis is the whole test path.

## Dependencies
- The file is mostly self-contained and relies on GCC builtins, standard syntax, or forward declarations rather than large local includes.
- Several behaviors also rely on GCC-specific language extensions or builtins present in the source itself.

## Integration Points
- The main integration point is GCC front-end semantic analysis: the test feeds a source pattern to the parser/type checker and expects the listed diagnostics.

## Risks
- Attribute diagnostics in this family are grammar- and wording-sensitive. Front-end refactors can preserve semantics but still break the testcase if diagnostic timing or message text changes.

## Test/Build Signals
- Compilation mode is declared inline via `/* { dg-do compile } */`.
- Driver options are part of the test contract via `/* { dg-options "-O0" } */`.
- An inline diagnostic expectation appears in `int *x __attribute__ ((counted_by (size))); /* { dg-error "attribute is not allowed for a non-field declaration" } */`.
- An inline diagnostic expectation appears in `int array __attribute__ ((counted_by (count))); /* { dg-error "attribute is not allowed for a non-array or non-pointer field" } */`.
- An inline diagnostic expectation appears in `int *array_1 __attribute__ ((counted_by (count))); /* { dg-error "attribute is not a field declaration in the same structure as" } */`.
- An inline diagnostic expectation appears in `int array_fam[] __attribute__ ((counted_by (count))); /* { dg-error "attribute is not a field declaration in the same structure as" } */`.
