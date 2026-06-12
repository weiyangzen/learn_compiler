# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.10/arg.mli
## Purpose
Versioned snapshot of the Arg command-line parsing interface. It defines the option-spec DSL and the public entry points that walk argv, dispatch typed handlers, and emit usage/help text.

## Important APIs/Data Structures
notable functions: `parse`, `parse_argv`, `usage`, `align`, `current` named types: `spec`, `key`, `doc`, `usage_msg`, `anon_fun` exceptions: `Help`, `Bad`

## Control Flow
The exposed control flow is parser-driven: callers build a `(key * spec * doc) list`, `parse` or `parse_argv` consumes arguments from left to right, invokes the callback embedded in each `spec`, advances `current`, and raises `Help` or `Bad` on terminal conditions. Because this is an `.mli` file, implementation details are intentionally absent; the control-flow discussion here is limited to the sequencing implied by the exported interface.

## Dependencies
This signature depends on `Set`.

## Integration Points
This file sits under the versioned `interfaces/3.10` snapshot tree, so its direct role is to preserve the public surface of `arg` for that compiler release. Within the listed bundle, the large `dune-rules.inc` generator table shows that corresponding `stdcompat__...` module interfaces and implementations are emitted from templates, so this snapshot is an obvious upstream contract for compatibility generation, review, and drift detection. Any consumer that wants a uniform API across compiler versions has to reconcile this exact signature with neighboring version snapshots.

## Risks
Mis-specified option tables can trigger `Bad`, `Rest` handlers can swallow positional arguments unexpectedly, and any version drift matters because compatibility code may depend on whether helpers like `align` are present. The report is based strictly on the signature snapshot, so hidden implementation costs or invariants may exist behind abstract types.

## Test/Build Signals
Signature-only file: it does not implement behavior directly, so build confidence comes from type-checking downstream code against it rather than from local execution. Within the listed snapshots, `3.10` is text-identical to `3.09` for this module, which is a strong stability signal. No later drift is visible inside the listed version slice for this module. No newer version is present in the listed work item, so this snapshot is the terminal comparison point here.
