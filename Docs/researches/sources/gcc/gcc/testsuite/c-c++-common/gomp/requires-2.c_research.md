# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/requires-2.c

## Purpose
- acts primarily as a negative compiler test that locks in OpenMP diagnostics; covers pragma families such as `requires`.

## Important APIs/Data Structures
- OpenMP directives under test: `#pragma omp requires	/* { dg-error "requires at least one clause" } */`; `#pragma omp requires unified_shared_memory,unified_shared_memory	/* { dg-error "too many 'unified_shared_memory' clauses" } */`; `#pragma omp requires unified_address	unified_address	/* { dg-error "too many 'unified_address' clauses" } */`; `#pragma omp requires reverse_offload reverse_offload	/* { dg-error "too many 'reverse_offload' clauses" } */`; `#pragma omp requires foobarbaz	/* { dg-error "expected 'unified_address', 'unified_shared_memory', 'self_maps', 'dynamic_allocators', 'reverse_offload' or 'atomic_default_mem_order' clause" } */`; `#pragma omp requires dynamic_allocators , dynamic_allocators	/* { dg-error "too many 'dynamic_allocators' clauses" } */`; `#pragma omp requires atomic_default_mem_order(seq_cst) atomic_default_mem_order(seq_cst)	/* { dg-error "too many 'atomic_default_mem_order' clauses" } */`; `#pragma omp requires atomic_default_mem_order (seq_cst)	/* { dg-error "more than one 'atomic_default_mem_order' clause in a single compilation unit" } */`
- Data is mostly carried by local loop indices, scalars, pointers, or arrays declared inside the test routines rather than by custom file-scope structures.

## Control Flow
- The file sequences 8 OpenMP pragma lines.
- DejaGnu annotations turn the control path into an oracle with 8 unique expected error patterns.

## Dependencies
- Build harness dependency: GCC testsuite `dg-*` directives embedded in comments drive compile mode, option selection, and expected diagnostics.
- No file-local `dg-options` override is present, so the test relies on the default harness configuration for this directory.
- The test is intentionally lightweight and avoids extra headers or helper libraries beyond whatever the OpenMP-enabled compiler front end supplies.

## Integration Points
- Primary integration point: the `c-c++-common/gomp` testsuite lane, which exercises shared C/C++ OpenMP parsing and semantic analysis.
- Offloading-related pragmas connect this file to target mapping, device selection, and host/device clause validation paths in the compiler.

## Risks
- Diagnostic wording is part of the contract here; even harmless text churn can fail the test. Representative patterns include `requires at least one clause`; `too many 'unified_shared_memory' clauses`.
- Offloading clauses are specification-dense; regressions can appear as front-end acceptance bugs, incorrect mapping semantics, or target-specific gating differences.

## Test/Build Signals
- Source size signal: 8 lines, 8 OpenMP pragma occurrences.
- No explicit `dg-do` annotation appears in the file; the effective action comes from directory defaults or surrounding testsuite policy.
- Expected diagnostic signals: 8 unique `dg-error` patterns.
