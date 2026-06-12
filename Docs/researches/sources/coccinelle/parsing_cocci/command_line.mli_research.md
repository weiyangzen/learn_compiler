# Research: sources/coccinelle/parsing_cocci/command_line.mli

## Purpose
`command_line.mli` exposes the argv-rewriting API for inline `-sp` semantic patches.

## Important APIs/Data Structures
The only exported function is `command_line : string list -> string list`. The type makes this a straightforward command-line preprocessing stage with no AST involvement.

## Control Flow
The interface suggests a pure argument transformation: given process arguments, return the effective arguments to use for the rest of the pipeline. The implementation decides whether rewriting is needed.

## Dependencies
The interface is self-contained and depends only on `string list`.

## Integration Points
This function should be called before any code that expects an on-disk semantic patch file. It complements `cocci_args.read_args`, which discovers extra arguments inside referenced patch files.

## Risks
The interface hides temp-file creation and stdout side effects performed by the implementation. Callers that assume the function is a pure in-memory rewrite may be surprised by filesystem and output behavior.

## Test/Build Signals
Behavior tests should verify pass-through when no `-sp` option is present and correct argv rewriting when it is. Because the public API is minimal, compatibility risk mostly lies in hidden side effects rather than type changes.
