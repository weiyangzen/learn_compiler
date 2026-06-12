# Research: sources/coccinelle/demos/ioctl_multiple_rules.c

## Purpose
A demo for rules that infer ioctl handlers from assignments to a `file_operations` table. It contrasts the registered `my_ioctl` callback with an unrelated `not_ioctl` function that has the same body shape.

## Important APIs/Data Structures
- Concrete call/definition surface includes `init`, `my_ioctl`, `foo`, `not_ioctl`.
- Named record types appearing in the file include `file_operations`.

## Control Flow
`init` assigns `my_ioctl` to `fops.ioctl`, after which both `my_ioctl` and `not_ioctl` are simple wrappers that call `foo(1)`. The interesting distinction is registration, not runtime control flow.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `init`, `my_ioctl`, `foo`, `not_ioctl`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
