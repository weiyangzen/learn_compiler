# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.10/digest.mli
## Purpose
MD5 digest interface snapshot for hashing strings, substrings, channels, and files, plus serialization to and from hexadecimal or channels.

## Important APIs/Data Structures
notable functions: `string`, `substring`, `channel`, `file`, `output`, `input`, `to_hex` named types: `t`

## Control Flow
Typical flow is source selection (`string`, `substring`, `channel`, `file`), digest computation, then persistence or formatting through `output`, `input`, and `to_hex`. Because this is an `.mli` file, implementation details are intentionally absent; the control-flow discussion here is limited to the sequencing implied by the exported interface.

## Dependencies
This signature depends on `out_channel`, `in_channel`, runtime primitive `caml_md5_chan`.

## Integration Points
This file sits under the versioned `interfaces/3.10` snapshot tree, so its direct role is to preserve the public surface of `digest` for that compiler release. Within the listed bundle, the large `dune-rules.inc` generator table shows that corresponding `stdcompat__...` module interfaces and implementations are emitted from templates, so this snapshot is an obvious upstream contract for compatibility generation, review, and drift detection. Any consumer that wants a uniform API across compiler versions has to reconcile this exact signature with neighboring version snapshots.

## Risks
The digest algorithm is legacy and unsuitable for security-sensitive use, and runtime symbol renames across versions matter for any generated bindings. The report is based strictly on the signature snapshot, so hidden implementation costs or invariants may exist behind abstract types.

## Test/Build Signals
Signature-only file: it does not implement behavior directly, so build confidence comes from type-checking downstream code against it rather than from local execution. Within the listed snapshots, `3.10` is text-identical to `3.09` for this module, which is a strong stability signal. No later drift is visible inside the listed version slice for this module. No newer version is present in the listed work item, so this snapshot is the terminal comparison point here.
