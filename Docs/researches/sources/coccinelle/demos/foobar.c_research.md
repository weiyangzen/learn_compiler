# Research: sources/coccinelle/demos/foobar.c

## Purpose
A richer call-pattern demo featuring nested calls, shadowing, and an `if` block. It gives semantic patches examples of `foo` as both function name and local identifier, plus nested `foo(foo(2))` syntax.

## Important APIs/Data Structures
- Concrete call/definition surface includes `main`, `foo`, `h`, `do_something`.

## Control Flow
Execution begins with several direct calls, then enters a conditional `if (foo(3))` block where a local variable named `foo` shadows the function identifier. The nested call and shadowing are the key structural features.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `foo`, `h`, `do_something`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
