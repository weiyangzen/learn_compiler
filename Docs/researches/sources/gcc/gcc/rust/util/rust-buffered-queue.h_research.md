# Research: sources/gcc/gcc/rust/util/rust-buffered-queue.h

## Purpose
This header defines a templated buffered queue that lazily pulls items from a token-like source while supporting lookahead, skipping, replacement, and ad hoc insertion. It is designed for frontend stages such as lexing or parsing that need buffered access over a stream.

## Important APIs/data structures
- `template <typename T, typename Source> class buffered_queue`.
- Core state: `Source source`, integer indices `start`/`end`, and `std::vector<T> buffer`.
- Main operations:
  - `peek(int n)` retrieves the element `n` slots ahead, filling the queue from `source.get().next()` as needed.
  - `skip(int n)` advances by `n + 1` and clears consumed slots.
  - `insert_at_front`, `insert`, and `replace_current_value` are mutation helpers intended for uncommon recovery or rewriting cases.

## Control flow
- `peek` computes how many buffered items are available, reads more when needed, and resizes/compacts the vector by moving the active window to the front if capacity is insufficient.
- Buffer growth uses a 1.5x expansion heuristic after accounting for the newly required items.
- `skip` calls `peek(n)` first to guarantee availability, then default-constructs over consumed entries, advances `start`, and resets both indices to zero when the queue becomes empty.
- `insert` and `insert_at_front` use `std::vector::insert`, which shifts existing elements and increments `end`.

## Dependencies
- Includes `rust-system.h`.
- Assumes `Source` supports `get().next()` and `T` is default-constructible because several operations use `T()`.
- Uses `rust_assert` heavily to enforce queue invariants.

## Integration points
- This is a reusable stream adapter for any frontend component that consumes a sequential source with lookahead requirements.
- The comments and method names strongly suggest lexer/parser use, especially where limited token insertion or replacement is needed for recovery or contextual tokenization.

## Risks
- Several methods are labeled `TODO` or “dirty hack”; `insert_at_front`, `insert`, and `replace_current_value` are explicitly low-confidence mutation paths.
- Returning `T` by value from `peek` can be expensive for large token objects unless `T` is cheap to copy.
- The queue assumes default construction and move semantics are valid for `T`, which narrows safe instantiations.
- Indices are signed `int`, not `size_t`, so extremely large streams could hit integer limits before container limits.

## Test/build signals
- No selftests are embedded.
- The dense internal assertions provide some runtime checking in assertion-enabled builds.
- The inline implementation means template breakage would surface immediately at compile time in users.
