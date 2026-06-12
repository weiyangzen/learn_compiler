# Research: sources/gcc/gcc/testsuite/gm2/iso/analysis/fail/Makefile

## Purpose
Acts as a minimal build harness for an analysis/fail testcase. It intentionally exposes almost no build graph beyond a clean target so the surrounding testsuite can control the scenario.

## Important APIs/Data Structures
Visible make targets: all, clean, force. The file deliberately keeps the interface small so the testsuite drives behavior externally.

## Control Flow
`make` enters one of the small targets (all, clean, force), with `clean` performing the only meaningful action.

## Dependencies
Depends on the surrounding test harness to invoke `make clean`; no standalone dependency graph is encoded here.

## Integration Points
The Makefile integrates only as a harness placeholder inside the fail-analysis directory.

## Risks
Many GM2 files are interface-only, so they verify contract shape more than deep runtime behavior. Negative tests are sensitive to exact parser or semantic diagnostics and can become brittle if error wording or recovery strategy changes.

## Test/Build Signals
Testsuite mode inferred from path: `fail`. The file itself advertises only a `clean` path; test orchestration lives outside the Makefile.
