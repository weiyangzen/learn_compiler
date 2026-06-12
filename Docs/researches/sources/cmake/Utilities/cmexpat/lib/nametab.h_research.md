# Research: sources/cmake/Utilities/cmexpat/lib/nametab.h

## Purpose
This header provides precomputed Unicode name-classification data for Expat. It compresses XML name-start and name-character membership into dense bitmaps and page maps so the parser can validate non-ASCII XML names efficiently without large branching logic.

## Important APIs/data structures
- `namingBitmap[]`: dense bitset storage encoding character membership classes.
- `nmstrtPages[]`: page index map for characters that may start XML names.
- `namePages[]`: page index map for characters that may continue XML names.
- All structures are `static const`, so they compile into read-only lookup tables local to each including translation unit.

## Control flow
- No explicit control flow in this file.
- Intended runtime flow in the including tokenizer code is:
  1. determine the Unicode page for a code point
  2. use `nmstrtPages` or `namePages` to locate the relevant bitmap slice
  3. test the corresponding bit in `namingBitmap`
  4. decide whether the code point may start or continue an XML name.
- The page arrays compress sparse Unicode ranges by mapping many pages to `0x00` or shared page entries.

## Dependencies
- No includes; pure data definitions.
- Requires the including code to know the bitmap layout and page-map interpretation.

## Integration points
- Supports the non-ASCII name-validation logic in Expat tokenization/parsing internals.
- Complements byte-classification tables such as `asciitab.h` by covering the wider Unicode space rather than single-byte fast paths.
- Because the arrays are `static const`, inclusion strategy matters: they are intended for use in one or a few implementation units rather than widespread header inclusion across many objects.

## Risks
- The data is opaque and difficult to audit manually; a single incorrect word can invalidate many Unicode code points.
- Being `static const` in a header can duplicate large tables into multiple translation units if included broadly, increasing binary size.
- The correctness of the including lookup algorithm is inseparable from the shape of these tables.

## Test/build signals
- Build signal: successful compilation of the including tokenizer code with these static tables.
- Functional signal: XML name acceptance/rejection tests for non-ASCII Unicode characters are the primary validation path.
- Performance signal: these compressed tables exist for speed, so parser benchmarks on Unicode-heavy documents indirectly validate the design choice.
