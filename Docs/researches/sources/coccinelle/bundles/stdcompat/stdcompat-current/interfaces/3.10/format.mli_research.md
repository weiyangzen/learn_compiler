# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.10/format.mli
## Purpose
Pretty-printing interface snapshot exposing box management, formatter configuration, tag handling, and printf-style combinators.

## Important APIs/Data Structures
notable functions: `open_box`, `close_box`, `print_string`, `print_as`, `print_int`, `print_float`, `print_char`, `print_bool`, `print_space`, `print_cut`, `print_break`, `print_flush` named types: `tag`, `formatter_tag_functions`, `formatter`

## Control Flow
The public flow is stateful: callers open boxes or tags, stream tokens and breaks to a formatter, then flush or close the structure. Advanced flows reconfigure formatter output functions and use continuation-based printers such as `kfprintf`/`ksprintf` and later `ifprintf`. Because this is an `.mli` file, implementation details are intentionally absent; the control-flow discussion here is limited to the sequencing implied by the exported interface.

## Dependencies
This signature depends on `Buffer.t`, `out_channel`, `formatter`.

## Integration Points
This file sits under the versioned `interfaces/3.10` snapshot tree, so its direct role is to preserve the public surface of `format` for that compiler release. Within the listed bundle, the large `dune-rules.inc` generator table shows that corresponding `stdcompat__...` module interfaces and implementations are emitted from templates, so this snapshot is an obvious upstream contract for compatibility generation, review, and drift detection. Any consumer that wants a uniform API across compiler versions has to reconcile this exact signature with neighboring version snapshots.

## Risks
Formatter state is easy to misuse if boxes are unbalanced, and small version-level additions change what generated compatibility shims can offer. The report is based strictly on the signature snapshot, so hidden implementation costs or invariants may exist behind abstract types.

## Test/Build Signals
Signature-only file: it does not implement behavior directly, so build confidence comes from type-checking downstream code against it rather than from local execution. Compared with `3.09`, `3.10` changes the surface: added values: `ifprintf`. No later drift is visible inside the listed version slice for this module. No newer version is present in the listed work item, so this snapshot is the terminal comparison point here.
