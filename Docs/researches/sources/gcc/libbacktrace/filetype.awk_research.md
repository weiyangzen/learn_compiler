# Research: sources/gcc/libbacktrace/filetype.awk

## Purpose
`filetype.awk` is a tiny build/helper script that classifies a binary blob by its leading magic bytes. It distinguishes ELF32, ELF64, PE/COFF, XCOFF32, XCOFF64, and Mach-O so higher-level scripts can choose the right `libbacktrace` backend or test expectation without linking a parser.

## Important APIs/Data Structures
- The script is a sequence of AWK regular-expression rules that match the first input record against octal-escaped magic constants.
- It prints one of `elf32`, `elf64`, `pecoff`, `xcoff32`, `xcoff64`, or `macho`, then exits immediately.
- There are no explicit data structures; the implicit state is AWK’s `NR` record counter, used to ensure only the first record participates in classification.

## Control Flow
The script reads input line-by-line but only accepts matches on `NR == 1`. Each rule compares the start of the first record against a known file signature. On the first successful match it prints the normalized format label and exits, preventing any later rules from firing. If nothing matches, the script exits silently, leaving the caller to interpret “unknown type.”

## Dependencies
- Standard AWK runtime.
- Input must preserve the leading bytes of the target file in a form AWK can read; in practice this usually means callers pass a short binary prefix rather than the whole file through locale-sensitive text processing.

## Integration Points
- This script is not part of the runtime library path; it is a support utility for build/test tooling around `libbacktrace`.
- Its output vocabulary maps directly to major parser implementations in the subtree, especially `elf.c` and `macho.c`.

## Risks
- AWK is not a robust binary-processing environment, so behavior can depend on the caller, locale, and implementation when NUL bytes are involved.
- The script only checks magic bytes, not deeper headers, so malformed or ambiguous files can be misclassified.
- Unknown formats fail closed with no output, which is simple but easy for callers to mishandle if they do not validate emptiness explicitly.

## Test/Build Signals
- The script is deterministic and trivial to smoke-test by piping known header prefixes and asserting exact stdout.
- Because it emits normalized backend names, it is useful in tests that verify dispatch logic without invoking the heavyweight parsers.
