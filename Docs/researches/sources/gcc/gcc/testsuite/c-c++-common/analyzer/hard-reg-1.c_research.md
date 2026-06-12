# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/hard-reg-1.c

## Purpose
This file is a small analyzer regression test that exists mainly to pin down a specific behavior on a reduced source pattern.

## Important APIs/data structures
- Defined functions: `get_from_hard_reg`
- Externally modeled APIs/calls: `asm`

## Control flow
- `get_from_hard_reg` (lines 3-8): primarily exercises call modeling for `asm`.

## Dependencies
- There are no unusual build-time dependencies beyond normal GCC testsuite compilation for this C source

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- the file is intentionally small, so even minor modeling changes in the targeted state machine or value-propagation rule can change the observed outcome.

## Test/build signals
- Harness directives: `{ dg-do compile { target x86_64-*-* } }`
