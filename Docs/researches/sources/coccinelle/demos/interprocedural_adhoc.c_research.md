# Research: sources/coccinelle/demos/interprocedural_adhoc.c

## Purpose
A hand-built interprocedural sample where `ioctl` dispatches to four wrappers and each wrapper calls `bar(1)`. It demonstrates whole-call-chain reasoning without needing a large code base.

## Important APIs/Data Structures
- Concrete call/definition surface includes `ioctl`, `g`, `h`, `w`, `z`, `bar`.

## Control Flow
`ioctl` performs four direct calls in sequence. Each callee is a leaf wrapper whose only effect is to invoke `bar(1)`, so an interprocedural analysis can collapse the chain to a repeated sink call.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `ioctl`, `g`, `h`, `w`, `z`, `bar`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
