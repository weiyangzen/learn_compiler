# Research: sources/coccinelle/demos/regexp2.c

## Purpose
A second regexp-oriented fixture with a single `WINE_ERR(0)` macro call. It complements `regexp.c` by giving regex demos a macro-like token stream instead of function definitions.

## Important APIs/Data Structures
- Concrete call/definition surface includes `foo`, `WINE_ERR`.

## Control Flow
The function body has one statement and no branching.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `foo`, `WINE_ERR`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
