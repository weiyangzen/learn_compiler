# Chunk Research: chunk_aeb5fa05f8b4_0016

Source path: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`
Line range: 2840-3246

## Scope

This chunk is a boundary-crossing slice inside `Program::CertiCoq_Benchmarks_lib_Binom_main`, in a generated Rust UI parser stress test marked `//@ build-pass`. The file models a CertiCoq/Gallina-derived binomial queue benchmark and intentionally encodes natural numbers as enormous nested `__nat_succ(...)` expressions.

Lines 2840-2872 finish construction of local queue `a`: they contain the final 28 visible `__nat_succ(` openers for the first `make_list` count, the base literal `0` with a very long closing-parenthesis run, then the empty list tail and empty priority queue argument.

Lines 2873-3246 begin construction of local queue `b`: they bind `let b =`, open `CertiCoq_Benchmarks_lib_Binom_insert_list(...)`, open `CertiCoq_Benchmarks_lib_Binom_make_list(...)`, and then add 371 visible `__nat_succ(` openers for the second generated natural-number argument. That second expression continues beyond this chunk.

## APIs

No new APIs, types, traits, modules, or macros are declared in this chunk.

The directly referenced APIs are:

- `__nat_succ(x: u64) -> u64`, the file-local checked successor helper used to encode Peano-style natural numbers.
- `Program::alloc<T>(&'a self, t: T) -> &'a T`, used to allocate and leak the nil list node passed as the second argument to the first `make_list` call.
- `Coq_Init_Datatypes_list::nil(PhantomData)`, the empty list constructor for the generated Coq list type.
- `Program::CertiCoq_Benchmarks_lib_Binom_empty()`, which returns an empty binomial priority queue.
- `Program::CertiCoq_Benchmarks_lib_Binom_make_list(n, l)`, which consumes a generated `u64` count and list tail to build a list of numbers.
- `Program::CertiCoq_Benchmarks_lib_Binom_insert_list(l, q)`, which inserts the generated list into a priority queue.

The visible `PhantomData` value is from `std::marker::PhantomData`, imported at file scope and used by the generated enum constructors to preserve lifetimes/type parameters.

## Control Flow

The chunk has no branching, loops, match arms, or independent item-level control flow. Its behavior is expression-driven inside `CertiCoq_Benchmarks_lib_Binom_main`.

The first part closes the `a` construction:

1. Previous lines opened `let a = self.CertiCoq_Benchmarks_lib_Binom_insert_list(self.CertiCoq_Benchmarks_lib_Binom_make_list(` and most of a 2000-call `__nat_succ` chain.
2. Lines 2840-2867 add the final 28 successor-call openers.
3. Line 2868 supplies the innermost `0`, closes the successor calls, and leaves a comma for the second `make_list` argument.
4. Lines 2869-2871 allocate `Coq_Init_Datatypes_list::nil(PhantomData)` and close the `make_list` call.
5. Line 2872 passes `self.CertiCoq_Benchmarks_lib_Binom_empty()` as the second `insert_list` argument and terminates `let a`.

The second part starts the `b` construction:

1. Line 2873 starts `let b =`.
2. Lines 2874-2875 open `insert_list(make_list(`.
3. Lines 2876-3246 add 371 successor-call openers for the first `make_list` argument.
4. The base literal, closing delimiters, nil tail allocation, empty queue argument, and semicolon for `b` occur after this chunk.

At runtime, the nested successor expressions evaluate from their later innermost `0` outward, with each `__nat_succ` applying one checked increment. The main test value of this code is parser/build survival under extreme expression depth and line length.

## State

This chunk completes one local binding and begins another:

- `a` is completed as a `CertiCoq_Benchmarks_lib_Binom_priqueue<'a>` produced by inserting a generated list into an empty queue.
- `b` is introduced but not completed in this line range; its initializer remains syntactically open at line 3246.

Heap-like state is created through `Program::alloc`, which boxes and leaks values to obtain references with the program lifetime. In this chunk, the visible allocation is the nil list node used as the tail argument to the first `make_list` call. Additional allocations happen inside `make_list`, `insert_list`, and `empty`, but those implementations are outside this chunk.

The numeric state is structural:

- Lines 2840-2868 finish the first Peano-encoded count. In whole-expression context, the first count contains 2000 `__nat_succ` calls.
- Lines 2876-3246 contribute the first 371 `__nat_succ` calls visible for the second count, whose whole-expression total is determined by later chunks.

No mutable variables, global state, unsafe code, I/O, or external process state are touched in this chunk.

## Dependencies

Direct same-file dependencies:

- `__nat_succ`, for the generated unary numeric encoding.
- `Coq_Init_Datatypes_list<'a, A>` and its `nil` variant.
- `CertiCoq_Benchmarks_lib_Binom_priqueue<'a>`, the priority-queue alias used by `a` and `b`.
- `Program::alloc`, `CertiCoq_Benchmarks_lib_Binom_make_list`, `CertiCoq_Benchmarks_lib_Binom_insert_list`, and `CertiCoq_Benchmarks_lib_Binom_empty`.
- The surrounding `impl<'a> Program` and containing `CertiCoq_Benchmarks_lib_Binom_main` method.

External/library dependency visible here is limited to `PhantomData`, already imported from the Rust standard library near the top of the file.

The chunk depends on earlier lines for the beginning of the `a` expression and on later lines for completion of the `b` expression. It is not independently parseable as Rust.

## Risks And Invariants

- The line range intentionally straddles expression boundaries. Treating it as one standalone balanced Rust fragment would be incorrect.
- The exact number of `__nat_succ(` openers is semantically relevant. Adding or removing one changes the `u64` passed to `make_list` and also risks delimiter imbalance.
- `__nat_succ` uses `checked_add(1).unwrap()`. Whole-expression overflow would panic at runtime, although these generated depths are far below `u64::MAX`.
- The very long line 2868 is expected generated code and is part of the parser stress case. Reformatting, folding into literals, or replacing with loops would change the test's compiler-stress coverage.
- The allocation model leaks boxed values intentionally through `Program::alloc`; this is acceptable for the generated benchmark/test shape but is not ordinary production memory management.
- The file-level tidy ignores for file length and line length are necessary because this chunk contains pathological indentation and delimiter density.

## Unresolved Cross-Chunk References

- Lines before 2840 contain the start of `CertiCoq_Benchmarks_lib_Binom_main`, `let a =`, the outer `insert_list` and `make_list` calls, and most of the first successor chain.
- Lines after 3246 continue the successor chain for `b`, eventually supply its base `0`, close the expression, allocate the nil list tail, and pass an empty priority queue.
- Later lines also merge `a` and `b` into `c`, call `CertiCoq_Benchmarks_lib_Binom_delete_max(c)`, and return either the extracted key or `0`.
- Whole-file or merged per-file analysis must combine adjacent chunks to verify the final delimiter balance, the complete second successor depth, and the end-to-end queue behavior.
