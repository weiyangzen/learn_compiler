# Research: sources/bcc/FAQ.txt

## Purpose
Operational FAQ for common BCC build, installation, Python binding, kernel, and permission failures. It is a troubleshooting integration document rather than executable source.

## Important APIs/Data Structures
Imported headers/modules: `bcc`.

## Control Flow
Readers follow symptom-to-resolution entries; each `Q:` block names an error and the following `A:` block gives commands or environment fixes.

## Dependencies
direct includes/imports `bcc`; BCC/libbcc, kernel eBPF support, debugfs/tracefs, and sufficient privileges; pyroute2 and Linux network namespace/veth/tc support; matching Linux kernel headers and runtime kernel features

## Integration Points
Integrated by path convention in the BCC source tree.

## Risks
requires root or elevated capabilities and kernel/BCC feature compatibility.

## Test/Build Signals
FAQ references `make test` and import failures as validation signals.
