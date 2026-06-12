# Research: sources/coccinelle/demos/type_fields.c

## Purpose
A field-type demo that selects `.ioctl` from two distinct operation structs. It is useful for semantic patches that look for field names across different containing types.

## Important APIs/Data Structures
- Concrete call/definition surface includes `foo`.
- Named record types appearing in the file include `file_operations`, `dir_operations`.

## Control Flow
Each `foo` function instantiates a different struct type and immediately passes `myfops.ioctl` to another `foo` call. There is no branching or data flow beyond member selection.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `foo`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
