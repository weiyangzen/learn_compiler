# Research: sources/coccinelle/demos/sgrep/a_and_b.c

## Purpose
An sgrep demo designed around ordering of `foo()` and `bar()` within four tiny test functions. It supports queries that distinguish both-call presence from relative order or multiplicity.

## Important APIs/Data Structures
- Concrete call/definition surface includes `test1`, `foo`, `bar`, `test2`, `test3`, `test4`.

## Control Flow
`test1` calls `foo` then `bar`, `test2` reverses the order, `test3` only calls `bar`, and `test4` calls `bar` followed by two `foo` invocations. Each function is otherwise linear.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `test1`, `foo`, `bar`, `test2`, `test3`, `test4`.

## Integration Points
The file integrates with semantic-grep demos under `sources/coccinelle/demos/sgrep`, where `spatch` is used in search mode rather than full transformation mode.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
