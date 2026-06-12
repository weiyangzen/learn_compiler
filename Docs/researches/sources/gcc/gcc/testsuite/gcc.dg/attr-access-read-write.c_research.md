# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-access-read-write.c

## Purpose
This compile-only validation suite exercises the full operand-checking surface for `access(read_write, ...)`. It parallels the read-only tests but adds the stricter rule that the referenced pointer must not be const-qualified.

## Important APIs/Data Structures
- `Macro `RDWR(...)` for `access(read_write, ...)`.`
- `Declarations covering missing arguments, bad spellings, const-qualified pointer rejection, non-pointer arguments, bad size-index operands, function-pointer operands, and accepted pointer-to-function declarations.`
- `A broad mix of `dg-error` annotations defining the expected failures.`

## Control Flow
The file first triggers generic syntax/arity failures, then walks through many declarations whose attribute operands intentionally refer to the wrong parameter kind, wrong value, or wrong qualifier. A small set of valid declarations at the end confirms that acceptable uses still parse and attach correctly.

## Dependencies
Important harness options: `dg-options "-fpermissive -Wall -ftrack-macro-expansion=0" `.

## Integration Points
It plugs into GCC's attribute parser plus the semantic checks that feed object-size analysis and other consumers of `read_write` metadata. The opening source comment frames the testcase as: PR middle-end/83859 - attribute to establish relation between parameters for buffer and its size { dg-do compile } { dg-options "-fpermissive -Wall -ftrack-macro-expansion=0" }.

## Risks
Qualifier handling and size-operand validation are both easy to regress. Like other diagnostic tests, this file also depends on stable message categories.

## Test/Build Signals
The primary harness mode is `dg-do compile `. Diagnostic matching is part of the pass condition via 19 expected error annotation(s), 1 expected warning annotation(s).
