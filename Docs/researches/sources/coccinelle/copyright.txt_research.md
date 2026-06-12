# Research: sources/coccinelle/copyright.txt

## Purpose
Captures top-level copyright ownership, GPLv2 distribution terms, warranty disclaimers, and notes about externally derived files and possible dual-licensing arrangements.

## Important APIs/Data Structures
This is legal/project metadata rather than executable API. The important data is the list of copyright holders, date ranges, GPLv2 terms, and the note that some file-level notices preserve external-license information.

## Control Flow
There is no executable control flow; consumers read the text as static legal documentation.

## Dependencies
Conceptually depends on the rest of the tree staying consistent with these statements and on file-level notices preserving any third-party attribution details.

## Integration Points
Integrates with packaging, release, redistribution, and compliance workflows rather than with runtime code paths.

## Risks
The main risk is documentary drift. If provenance or licensing practice changes without updating this file, the source tree can remain buildable while its legal metadata becomes misleading.

## Test/Build Signals
There are no direct build signals. Validation comes from release/compliance review and consistency checks against per-file notices.
