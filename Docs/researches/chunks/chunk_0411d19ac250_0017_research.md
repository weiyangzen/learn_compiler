# Chunk Research: chunk_0411d19ac250_0017

Source path: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`
Line range: 3247-3504

## Scope

This chunk is a continuation-only fragment inside `Program::CertiCoq_Benchmarks_lib_Binom_main`, not a standalone Rust item. Every visible line in the requested range is one nested call expression:

```rust
__nat_succ(
```

The range contributes 258 consecutive `__nat_succ(` layers to the second generated Peano-style numeric literal in `CertiCoq_Benchmarks_lib_Binom_main`. That literal begins before this chunk at line 2876, as the `n` argument to:

```rust
self.CertiCoq_Benchmarks_lib_Binom_make_list(...)
```

and does not close until after this chunk, at line 4877, where the innermost `0` and the accumulated closing parentheses appear.

The file is a `//@ build-pass` parser UI regression test derived from generated CertiCoq/Gallina binomial queue code. Its purpose is to ensure the compiler can gracefully parse and compile extremely deep, generated Peano-style expressions with very long lines and very deep parenthesization.

## APIs

No API is declared, defined, exported, or completed in lines 3247-3504. The chunk only references one existing helper:

- `__nat_succ(x: u64) -> u64`, defined near the top of the file, which computes `x.checked_add(1).unwrap()`.

The visible calls are part of a larger expression used by existing APIs outside this chunk:

- `CertiCoq_Benchmarks_lib_Binom_main(&self) -> CertiCoq_Benchmarks_lib_Binom_key<'a>` constructs two priority queues, merges them, deletes the maximum, and returns the selected key or `0`.
- `CertiCoq_Benchmarks_lib_Binom_make_list(&self, n: u64, l: &list<u64>) -> &list<u64>` consumes the generated Peano value and builds a list of numeric keys.
- `CertiCoq_Benchmarks_lib_Binom_insert_list` consumes that generated list and inserts each value into a binomial priority queue.

Because the range contains only expression continuation lines, it has no local visibility modifiers, generics, lifetimes, trait impls, associated items, macros, or type aliases.

## Control Flow

There is no local branching, looping, matching, early return, allocation, or I/O in the requested lines. The apparent control flow is a pure nested expression chain:

1. Surrounding code starts `let b = self.CertiCoq_Benchmarks_lib_Binom_insert_list(...)`.
2. Its first argument is `self.CertiCoq_Benchmarks_lib_Binom_make_list(n, nil)`.
3. The `n` argument is represented as thousands of nested `__nat_succ(` calls over `0`.
4. This chunk supplies a middle segment of that nesting.
5. Later lines close the nesting, provide the empty list seed, and pass `self.CertiCoq_Benchmarks_lib_Binom_empty()` as the queue argument.

At runtime, if reached normally, these calls evaluate from the innermost `0` outward. Each `__nat_succ` increments the result by one with checked arithmetic. This chunk therefore contributes 258 increments to the total value of the second generated list length. The full second literal contains 2001 visible `__nat_succ(` calls from lines 2876-4877, so the surrounding `make_list` call receives `2001` if all increments succeed.

The first generated list in `main` is separate and ends immediately before `let b`; it contains 2000 `__nat_succ(` calls. This chunk belongs only to the second list literal.

## State And Data Effects

The chunk has no direct state mutation. Its only semantic effect is value construction by nested function calls.

Relevant state is inherited from surrounding code:

- `__nat_succ` uses `u64::checked_add` and unwraps the result, so the expression is panic-capable if the Peano literal overflows `u64`. The visible total is far below that limit.
- The computed `u64` is passed as `n` to `CertiCoq_Benchmarks_lib_Binom_make_list`, which recursively allocates list nodes through `Program::alloc`.
- `Program::alloc` intentionally leaks boxed values to manufacture references with lifetime `'a`, so the later list/tree structures persist for the duration of the test process.
- The generated `b` queue state is not completed in this chunk; it is assembled after the expression closes outside the range.

There are no local variables introduced in this chunk. The only data dependency flowing through each visible line is the implicit pending argument to the next outer `__nat_succ` call.

## Dependencies

Direct dependency:

- `__nat_succ`, defined earlier in the same file, must remain a callable `fn(u64) -> u64`.

Surrounding dependencies needed to give this fragment meaning:

- `CertiCoq_Benchmarks_lib_Binom_main`, whose body owns this expression.
- `CertiCoq_Benchmarks_lib_Binom_make_list`, which expects the completed nested expression as a `u64` list length.
- `Coq_Init_Datatypes_list::nil(PhantomData)`, supplied after the nested expression as the seed list.
- `CertiCoq_Benchmarks_lib_Binom_empty`, supplied after the `make_list` call as the initial queue for `insert_list`.
- `CertiCoq_Benchmarks_lib_Binom_insert_list`, which consumes the generated list and returns the `b` priority queue.

The broader file depends only on `std::marker::PhantomData` plus standard integer checked arithmetic and conversion helpers. This chunk introduces no new crate, module, or macro dependencies.

## Risks And Invariants

- The syntax is intentionally fragile under manual editing. Removing, adding, or moving any `__nat_succ(` line changes the number represented by the generated Peano literal and can also unbalance parentheses that close much later.
- The chunk starts and ends mid-expression. Any parser, formatter, or research tooling that assumes chunk boundaries align with Rust items will misclassify this range unless it tracks surrounding context.
- The range has extreme indentation: line 3247 has 750 leading spaces and line 3504 has 1264 leading spaces. This is covered by the file-level `// ignore-tidy-linelength` and `// ignore-tidy-filelength` comments, and it is part of what the parser regression is exercising.
- The generated expression creates deep nested call structure rather than an ordinary integer literal. Compiler parser, AST lowering, type checking, borrow checking, and codegen must avoid stack overflows or pathological behavior while processing it.
- `__nat_succ` uses checked arithmetic. If future generated chunks raise the count close to `u64::MAX`, the expression would panic at runtime, although this test's current 2001-deep second literal is safe.
- Because this is a `build-pass` UI test, preserving compilability is more important than preserving readable style. Running rustfmt or normalizing the Peano expression would likely defeat the test's purpose.

## Unresolved Cross-Chunk References

- The beginning of the containing expression is outside this chunk. Lines 2873-2876 start `let b = self.CertiCoq_Benchmarks_lib_Binom_insert_list(self.CertiCoq_Benchmarks_lib_Binom_make_list(__nat_succ(...`.
- The base case and closing parentheses are outside this chunk. Line 4877 contains the innermost `0` and closes the accumulated `__nat_succ` calls for the second list length.
- The second `insert_list` call is completed after this chunk by the seed list allocation at lines 4878-4880 and `self.CertiCoq_Benchmarks_lib_Binom_empty()` at line 4881.
- The resulting `b` queue is merged with `a` after this chunk at lines 4882-4885, then passed to `CertiCoq_Benchmarks_lib_Binom_delete_max`.
- The helper definitions for `__nat_succ`, `make_list`, `insert_list`, queue construction, merging, and deletion all occur outside the requested line range.
