# Research: sources/automake/lib/config.sub

## Purpose
Validates and canonicalizes user-supplied configuration aliases or partially specified system names into normalized CPU-vendor-OS or CPU-vendor-kernel-OS forms.

## Important APIs/Data Structures
Key shell variables are `field1`..`field4`, `basic_machine`, `basic_os`, `cpu`, `vendor`, `kernel`, `os`, and `obj`. The script’s main data structure is a sequence of very large `case` tables that decode aliases, normalize CPU/vendor/OS names, apply default vendors/OSes, and validate allowed combinations.

## Control Flow
After option parsing and arity checks, the script splits the input on dashes, decides whether it has one to four logical components, and assigns provisional machine/OS parts. It then decodes one-component aliases into canonical CPU/vendor pairs, canonicalizes vendor aliases, splits or infers kernel/OS layers, normalizes many OS naming variants, applies default OSes for certain machines, validates recognized OS and object-format names, checks synthetic CPU/OS restrictions, validates kernel/OS combinations, infers vendor names when they were unknown, and finally prints the canonical string.

## Dependencies
Uses portable Bourne shell plus `sed` and `echo`; the implementation is intentionally conservative to support older systems.

## Integration Points
This script is the canonicalization partner to `sources/automake/lib/config.guess`: `config.guess` discovers a likely host type, and `config.sub` normalizes explicit or guessed triples into accepted canonical forms. It is packaged alongside the other Automake helper scripts under `sources/automake/lib`.

## Risks
The huge alias/validation tables are easy to regress when adding new platforms, kernels, libc names, or file formats. Some normalization rules depend on subtle ordering, especially around two-part vs three-part names and kernel/libc combinations. Because packages often vendor this script, stale copies can reject newly valid triplets even when Automake itself is current.

## Test/Build Signals
The script has stable `--help`, `--version`, and `--time-stamp` modes and emits detailed “Invalid configuration” diagnostics naming the rejected component. The `timestamp='2025-07-10'` line is the definitive build-helper revision signal in this copy. Its final canonical echo is the primary success signal consumed by configure/build tooling.
