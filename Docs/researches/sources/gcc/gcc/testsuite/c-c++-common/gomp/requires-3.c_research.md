# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/requires-3.c

## Purpose
- acts primarily as a negative compiler test that locks in OpenMP diagnostics; covers pragma families such as `requires`.

## Important APIs/Data Structures
- OpenMP directives under test: `#pragma omp requires atomic_default_mem_order(foobar)	/* { dg-error "expected 'acq_rel', 'acquire', 'relaxed', 'release' or 'seq_cst'" } */`; `#pragma omp requires atomic_default_mem_order (	/* { dg-error "expected 'acq_rel', 'acquire', 'relaxed', 'release' or 'seq_cst'" } */`; `#pragma omp requires atomic_default_mem_order(seq_cst),	/* { dg-error "expected end of line before ',' token" } */`; `#pragma omp requires atomic_default_mem_order(acquire)	/* { dg-error "more than one 'atomic_default_mem_order' clause in a single compilation unit" } */`
- Data is mostly carried by local loop indices, scalars, pointers, or arrays declared inside the test routines rather than by custom file-scope structures.

## Control Flow
- The file sequences 4 OpenMP pragma lines.
- DejaGnu annotations turn the control path into an oracle with 4 unique expected error patterns.

## Dependencies
- Build harness dependency: GCC testsuite `dg-*` directives embedded in comments drive compile mode, option selection, and expected diagnostics.
- No file-local `dg-options` override is present, so the test relies on the default harness configuration for this directory.
- The test is intentionally lightweight and avoids extra headers or helper libraries beyond whatever the OpenMP-enabled compiler front end supplies.

## Integration Points
- Primary integration point: the `c-c++-common/gomp` testsuite lane, which exercises shared C/C++ OpenMP parsing and semantic analysis.
- Offloading-related pragmas connect this file to target mapping, device selection, and host/device clause validation paths in the compiler.

## Risks
- Diagnostic wording is part of the contract here; even harmless text churn can fail the test. Representative patterns include `expected 'acq_rel', 'acquire', 'relaxed', 'release' or 'seq_cst'`; `expected '\\\)' before end of line`.
- Offloading clauses are specification-dense; regressions can appear as front-end acceptance bugs, incorrect mapping semantics, or target-specific gating differences.

## Test/Build Signals
- Source size signal: 6 lines, 4 OpenMP pragma occurrences.
- No explicit `dg-do` annotation appears in the file; the effective action comes from directory defaults or surrounding testsuite policy.
- Expected diagnostic signals: 4 unique `dg-error` patterns.
