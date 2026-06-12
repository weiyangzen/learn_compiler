# Research: sources/cmake/Tests/RunCMake/CMP0163/CMP0118-NEW/CMP0163-WARN-Test13-stderr.txt

## Purpose
This stderr fixture is a combined diagnostic-and-matrix oracle for `CMP0163-WARN-Test13-stderr.txt`. It expects directory-scope warnings/errors and then checks the resulting GENERATED-property state table for the involved generated sources.

## Important APIs/Data Structures
CMake warning/error regex blocks, stack-trace anchors, and repeated `Generated_*.txt` property rows. The important data structure is the ordered stderr transcript itself, represented as regex-escaped lines rather than executable code.

## Control Flow
The file matches leading policy or directory-scope diagnostics (2 CMP0118 author-warning match(es); 3 add_custom_command TARGET-scope error(s)), then records 42 property observations across 7 generated-source labels.

## Dependencies
It depends on subdirectory helper code emitting both the diagnostic preamble and the source-state table in a stable order. The repeated diagnostics suggest multi-target or multi-directory coverage in the shared body.

## Integration Points
It pairs with CMP0163-WARN-Test13-result.txt, CMP0163-WARN-Test13.cmake and captures the observable boundary between policy enforcement (`set_property`, `add_subdirectory`, or `add_custom_command`) and resulting GENERATED visibility.

## Risks
These mixed fixtures are high-maintenance because they bind together several independent surfaces: policy wording, call-stack formatting, directory ownership rules, and property tables.

## Test/Build Signals
Observed signal counts: 16 positive property rows, 26 negative property rows, and diagnostics for 2 CMP0118 author-warning match(es), 3 add_custom_command TARGET-scope error(s).'
