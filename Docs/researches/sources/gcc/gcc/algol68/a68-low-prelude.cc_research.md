# Research: sources/gcc/gcc/algol68/a68-low-prelude.cc

## Purpose
This file contains lowering handlers for standard prelude operators, procedures, and environment enquiries defined by the Algol 68 front end. It is the bridge from parser-installed prelude token handlers to concrete GENERIC expressions and runtime/library hooks.

## Important APIs/Data Structures
The file exports a large family of `a68_lower_*` handlers, each taking `(NODE_T *p, LOW_CTX_T ctx)` and returning a lowered GCC `tree`.
Representative groups include scalar arithmetic/comparison handlers such as `a68_lower_plus_int`, `a68_lower_real_eq3`, and `a68_lower_bool_ne3`; assignment-operator forms such as `a68_lower_plusab3` and `a68_lower_divab3`; bounds/shape enquiries such as `a68_lower_upb2`, `a68_lower_lwb3`, and `a68_lower_elems3`; string/char helpers such as `a68_lower_string_plus3`, `a68_lower_string_mult3`, and `a68_lower_repr2`; bits helpers such as `a68_lower_bin2`, `a68_lower_bitand3`, and `a68_lower_shl3`; environment values such as `a68_lower_maxint`, `a68_lower_pi`, and `a68_lower_blank`; math-procedure values such as `a68_lower_sqrt` and `a68_lower_long_log`; complex constructors/selectors; lengthening/shortening helpers; and random-runtime entry points.

## Control Flow
Most handlers follow a common pattern: lower operands with `a68_lower_tree`, then delegate to a typed helper from other lowering files or build a simple GENERIC expression directly.
Assignment-operator handlers are slightly richer: they consolidate the left-hand side into a name/reference shape, save it, compute the derived operation on the dereferenced value, and then call `a68_low_assignation`.
Bounds and element-count enquiries use shared local helpers (`upb`, `lwb`, `elems`) that normalize dimensions and optionally emit runtime dimension checks for rows and multiples.
The many standard math-procedure constants return addresses of builtin functions, leaving actual invocation to later deproceduring/call lowering.

## Dependencies
This file is a consumer of almost every specialized lowering helper elsewhere: integers, reals, bits, strings, chars, complexes, rows, union/assignment logic, runtime libcalls, and generic dispatch helpers.
It also depends on parser-side installation of `LOWERER` hooks for standard-prelude identifiers and operators.

## Integration Points
`a68-low-units.cc` and the generic dispatcher in `a68-low.cc` reach this file indirectly whenever an identifier or operator token carries a prelude lowerer.
The file is therefore the semantic implementation of most built-in Algol 68 surface syntax.

## Risks
The file is broad rather than deep, so the main risk is semantic drift across many thin wrappers: if a helper signature or mode assumption changes elsewhere, a large number of handlers can become stale.
Several environment/procedure handlers intentionally return function addresses rather than calls, which is correct for deproceduring semantics but easy to misuse when reading call sites.

## Test/Build Signals
The strongest build signal is that parser-installed lowerers resolve to functions with the expected signature and callers type-check.
Runtime confidence comes from broad language-coverage tests: arithmetic, strings, bits, bounds enquiries, environment constants, complex operations, coercions, and random/runtime-backed procedures all exercise this file heavily.
