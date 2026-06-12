# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/deref-before-check-pr112790.c

## Purpose
Reproducer for false positive from -Wanalyzer-deref-before-check inlined functions. In practice this file acts as a focused GCC analyzer regression that locks in the expected diagnostic behavior for this reduced example.

## Important APIs/data structures
- Defined functions: `set_blocksize`, `sync_blockdev`
- Named structs/types in play: `struct inode`, `struct block_device`
- Externally modeled APIs/calls: `filemap_write_and_wait`

## Control flow
- `set_blocksize` (lines 16-21): calls local helpers `sync_blockdev`; has conditional branches that split analyzer state; uses `dg-bogus` checks to forbid false positives such as `pointer 'bdev' is dereferenced here`.
- `sync_blockdev` (lines 23-27): has conditional branches that split analyzer state; uses `dg-bogus` checks to forbid false positives such as `check of 'bdev' for NULL after already dereferencing it`.

## Dependencies
- Optimization level is part of the test contract and can affect inlining/path reconstruction

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- the file is guarding against false positives, so over-eager state merging or nullness/resource heuristics are the main regression risk.

## Test/build signals
- Harness directives: `{ dg-additional-options "-O2 -g -fno-delete-null-pointer-checks" }`
- Forbidden diagnostics: `pointer 'bdev' is dereferenced here`, `check of 'bdev' for NULL after already dereferencing it`
