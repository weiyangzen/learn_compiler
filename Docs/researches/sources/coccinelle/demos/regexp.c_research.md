# Research: sources/coccinelle/demos/regexp.c

## Purpose
A function-name corpus for plain regexp demos containing `foo`, `bar`, `foobar`, `barfoobar`, and `barfoo`. It is tailored for prefix, suffix, and substring discrimination.

## Important APIs/Data Structures
- Concrete call/definition surface includes `foo`, `bar`, `foobar`, `barfoobar`, `barfoo`.

## Control Flow
Each function is an independent single-return leaf; the file's semantics are in the names, not the behavior.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `foo`, `bar`, `foobar`, `barfoobar`, `barfoo`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
