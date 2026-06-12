# Research: sources/bcc/debian/rules

## Purpose
Debian debhelper rules file that drives configure, build, install, and package-specific overrides for BCC.

## Important APIs/Data Structures
No callable API is defined; the file contributes declarative configuration or documentation.

## Control Flow
No runtime control flow; the file is interpreted by humans or packaging/build tools according to its format.

## Dependencies
Clang/LLVM libraries and headers

## Integration Points
Integrated by path convention in the BCC source tree.

## Risks
main risk is staleness relative to adjacent code or package behavior.

## Test/Build Signals
validated by consumers reading this file as part of build, package, or example execution.
