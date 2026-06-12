# Research: sources/autoconf/lib/m4sugar/foreach.m4

## Purpose
This file provides performance-oriented replacements for recursive M4sugar list-processing macros on older GNU M4 releases, especially 1.4.x. Its goal is to avoid quadratic rescanning of `$@` by rewriting recursive patterns in terms of `m4_for` and temporary helper macros.

## Important APIs/data structures
- Internal iteration primitives:
  - `_m4_foreach`, `_m4_foreach_`
  - `_m4_cond`, `_m4_cond_`, `_m4_cond__`
  - `_m4_bpatsubsts`, `_m4_bpatsubsts_`, `_m4_bpatsubsts__`
  - `_m4_shiftn`
- Public or replacement-facing helpers:
  - `m4_case`
  - `m4_bmatch`
  - `m4_do`
  - `m4_dquote_elt`
  - `m4_reverse`
  - `m4_map_args_pair`
  - `m4_join`
  - `m4_joinall`
- Collection/comparison helpers later in the file:
  - `_m4_list_cmp_raw`, `_m4_list_pad`, `_m4_list_cmp`, `_m4_list_cmp_`, `_m4_list_cmp__`
  - `_m4_minmax`
  - `_m4_set_add_all_clean`, `_m4_set_add_all_check`
- The dominant implementation pattern is a temporary macro such as `_m4_f`, `_m4_b`, `_m4_c`, `_m4_p`, or `_m4_r` whose body is generated once with `m4_for` and then invoked with the original arguments.

## Control flow
The file starts by documenting the complexity motivation: naive `$@` recursion in GNU M4 1.4.x rescans arguments repeatedly, producing O(n^2) time and memory behavior. Each optimized macro therefore follows a similar flow:
1. Validate or branch on argument count with `m4_if`.
2. Use `m4_for` and helper templates to synthesize a temporary macro body tailored to the current arity.
3. Invoke the temporary macro on the original arguments.
4. Self-clean via `_m4_popdef(...)`.

For example, `_m4_foreach` emits a helper that expands `PRE[ARG]POST[]` once per argument without recursive rescanning. `m4_case` builds a single `m4_if` chain. `m4_bmatch` composes a regex-dispatch helper that disables itself after the first match. `m4_do`, `m4_reverse`, `m4_map_args_pair`, and join/list helpers all reuse the same pattern to trade extra macro generation for less repeated scanning of user input.

## Dependencies
- Requires GNU M4 and M4sugar primitives such as `m4_for`, `m4_if`, `m4_eval`, `m4_pushdef`, `m4_popdef`, `m4_unquote`, `m4_bregexp`, `m4_bpatsubst`, and quoting helpers.
- The header explicitly says it must be kept in sync with `m4sugar.m4`, implying parallel definitions or conditional inclusion logic elsewhere in the macro stack.
- Intended to be conditionally included only when M4 likely has quadratic recursion behavior, based on absence of `__m4_version__`.

## Integration points
- Distributed as part of `dist_m4sugarlib_DATA` in `sources/autoconf/lib/local.mk` and included in `m4sugar_m4f_dependencies` in `sources/autoconf/lib/freeze.mk`.
- Serves as a low-level performance layer for higher-level macro libraries such as M4sh and Autotest, which depend heavily on list transforms, dispatch, quoting, and set operations.
- Frozen packaging through `lib/m4sugar/m4sugar.m4f` and `lib/m4sugar/m4sh.m4f` indirectly captures behavior from this file when the compatibility path is enabled.

## Risks
- The file deliberately uses `$10`-style positional references, which the comments note are non-POSIX and potentially not future-proof for later M4 implementations.
- Performance assumptions are version-sensitive: improvements for M4 1.4.x can be pessimizations for M4 1.6+, so incorrect inclusion decisions can slow modern builds.
- Temporary macro synthesis is compact but hard to reason about. Small quoting or off-by-one mistakes can corrupt many list-processing primitives at once.
- The requirement to keep the file synchronized with `m4sugar.m4` creates maintenance risk if one copy changes without the other.

## Test/build signals
- `sources/autoconf/lib/local.mk` distributes this file, tags it, and includes it in forbidden-pattern scans.
- `sources/autoconf/lib/freeze.mk` makes it part of `m4sugar_m4f_dependencies`, so frozen macro libraries rebuild after edits.
- Real validation comes from expanding downstream Autoconf/M4sh/Autotest macros on environments that trigger this compatibility path, especially older GNU M4 releases where the performance difference matters.
