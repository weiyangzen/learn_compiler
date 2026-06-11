# Research: sources/bpftrace/tests/types.cpp

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/bpftrace/tests/types.cpp`
Purpose: unit tests for `SizedType` stringification via `operator<<`. `to_str()` centralizes rendering and the test exercises scalar ints, strings, inet/buffer, pointers, arrays, tuples, map aggregate pseudo-types (`sum_t`, `avg_t`, etc.), stacks, timestamps, symbols, and sentinel types like `none`/`void`.

Dependencies: `types.h`, `struct.h`, and the `Create*` constructors for `SizedType` instances. Integration role: locks down the textual type format used in diagnostics, typeinfo, and probably user-visible output.

Risks/study notes: formatting is semantically important here; even cosmetic printer changes will fail tests. The buffer test documents hidden metadata headroom (`CreateBuffer(10)` prints `buffer[14]`), which is easy to forget.
