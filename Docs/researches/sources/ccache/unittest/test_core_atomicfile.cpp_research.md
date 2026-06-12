# Research: sources/ccache/unittest/test_core_atomicfile.cpp

## Purpose
This file validates `core::AtomicFile` semantics: staged writes should become visible only after `commit()`, and abandoned temporary output should be discarded.

## Important APIs/data structures
- `core::AtomicFile` with `Mode::text`.
- `AtomicFile::write` overloads for string and byte-vector input.
- `AtomicFile::stream()` for FILE*-based writes.
- `AtomicFile::commit()`.
- `util::read_file` and `util::DirEntry` for postconditions.

## Control flow
The first test writes the word `hello` through three different write paths and commits, then verifies the final file contents. The second test relies on scope exit without `commit()` and confirms that no target file is left behind.

## Dependencies
The suite uses `ccache/core/atomicfile.hpp`, `ccache/util/file.hpp`, `ccache/util/direntry.hpp`, doctest, and `testutil.hpp`.

## Integration points
`AtomicFile` underpins safe updates of cache metadata and other on-disk state. The suite specifically checks mixed write APIs, which matters for callers that combine stream-oriented and buffer-oriented output.

## Risks
Coverage is minimal: it does not exercise binary mode, rename failures, permissions, or crash-safety across processes. Still, it locks down the core transactional contract that callers rely on.

## Test/build signals
The `core::AtomicFile` suite is a small but meaningful signal that atomic staged writes and cleanup-on-abandon still work in the test sandbox.
