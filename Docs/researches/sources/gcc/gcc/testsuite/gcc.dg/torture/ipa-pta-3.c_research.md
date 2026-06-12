# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/ipa-pta-3.c

## Purpose
This file targets interprocedural points-to analysis for `ipa-pta-3.c`. It gives GCC several small pointer-producing call paths and then checks the IPA dump for the exact merged points-to conclusion.

## Important APIs/Data Structures
Important elements are the helper functions `__attribute__`, `main`, any aggregate types such as none beyond the translation unit itself, and the global sink pointer that receives analyzed addresses. Functions: `__attribute__`, `main`.

## Control Flow
Each test function creates one pointer relation, often with address arithmetic or field selection, passes it to a noinline sink, and relies on `-fdump-ipa-pta2-details` to expose the resulting alias set.

## Dependencies
This translation unit is mostly self-contained and depends on GCC builtin handling plus the standard headers it includes.

## Integration Points
Integration points are the IPA PTA pass, noinline barriers that preserve the intended call graph, and `scan-ipa-dump` assertions that treat dump text as the public signal. Relevant DejaGnu hooks include `dg-do run `, `dg-additional-options "-fipa-pta" `.

## Risks
Risks are overly imprecise alias merging, missed field sensitivity, and changes to dump formatting that could break the test even when analysis remains semantically correct.

## Test/Build Signals
This file is exercised in `run` mode. Build signals are compile-only with optimization enabled; success is defined by matching the expected `pta2` dump text rather than by runtime behavior.
