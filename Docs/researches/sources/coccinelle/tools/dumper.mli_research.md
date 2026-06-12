# Research: sources/coccinelle/tools/dumper.mli

## Purpose
This interface file defines the public contract for the `dumper` utility in Coccinelle’s `tools` area. It documents the callable surface and data exposed to downstream tooling without requiring consumers to depend on implementation details.

## Important APIs/data structures
Visible module dependencies/usages: W, M.

## Control flow
Control flow is mostly top-level configuration and helper composition.

## Dependencies
It depends on OCaml modules such as W, M.

## Integration points
This tool integrates with the broader Coccinelle workflow as an auxiliary command, not as the core matcher. The interface acts as the contract boundary that other OCaml compilation units compile against.

## Risks
These utilities are small but operationally sensitive: they often assume a specific input format, repository layout, or surrounding build environment.

## Test/build signals
Build health is signaled first by successful OCaml compilation inside the `sources/coccinelle/tools` build targets.
