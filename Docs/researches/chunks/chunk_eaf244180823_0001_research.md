# Chunk Research: chunk_eaf244180823_0001

Source: `sources/rust/tests/ui/parser/survive-peano-lesson-queue.rs`
Line range: 1-1341

## Scope

This chunk covers the prologue and the first 1341 lines of a generated Rust UI parser stress test. The file is marked `//@ build-pass` and uses `ignore-tidy-filelength`/`ignore-tidy-linelength`; comments state that it is lightly modified generated code from `rust-lang/rust#122715`, originally a Gallina/CertiCoq-style binomial queue whose Peano natural-number encoding creates intentionally extreme nested syntax. The chunk contains all local data-model definitions and the complete binomial-queue implementation through `CertiCoq_Benchmarks_lib_Binom_delete_max`. It then enters `CertiCoq_Benchmarks_lib_Binom_main` and stops in the middle of a deeply nested `__nat_succ(...)` expression.

## APIs And Entry Points

- File-level test configuration:
  - `//@ build-pass` declares that this parser stress fixture is expected to compile successfully.
  - Tidy ignores cover deliberate file length and line length.
  - `#![allow(...)]` suppresses dead code, non-CamelCase names, unused imports, non-snake-case names, and unused variables produced by code generation.
- Low-level generated helpers:
  - `__nat_succ(x: u64) -> u64` uses `checked_add(1).unwrap()` to encode Peano successor over `u64`.
  - `__nat_elim!` expands a natural-number eliminator into a zero case or predecessor-bound successor case.
  - `__andb!` and `__orb!` are direct boolean `&&`/`||` wrappers.
  - `__pos_onebit`, `__pos_zerobit`, and `__pos_elim!` model positive-number bit constructors/destructors over `u64`.
  - `__Z_frompos`, `__Z_fromneg`, and `__Z_elim!` model signed integer construction/deconstruction over `i64`.
  - `__N_frompos` and `__N_elim!` model natural-or-positive elimination over `u64`.
  - `__pair`, `__pair_elim!`, and `__mk_pair` model generated pair construction and destructuring.
  - `hint_app` is an identity shim for applying `&dyn Fn` values in generated continuation code.
- Data types:
  - `Coq_Init_Datatypes_list<'a, A>` is a generated immutable cons list with `nil(PhantomData<&'a A>)` and `cons(PhantomData<&'a A>, A, &'a list)`.
  - `CertiCoq_Benchmarks_lib_Binom_key<'a>` is a `u64` alias.
  - `CertiCoq_Benchmarks_lib_Binom_tree<'a>` is either `Node(PhantomData<&'a ()>, key, left_tree, right_tree)` or `Leaf(PhantomData<&'a ()>)`.
  - `CertiCoq_Benchmarks_lib_Binom_priqueue<'a>` is a borrowed list of borrowed binomial trees.
- Allocation and closure host:
  - `Program::new` constructs the zero-sized host.
  - `Program::alloc<T>` boxes and leaks any value, returning a reference with the program lifetime.
  - `Program::closure<TArg, TRet>` boxes and leaks a closure as `&dyn Fn`.
- Numeric comparison:
  - `Coq_Init_Nat_leb` recursively compares `n <= m` by eliminating both Peano-style `u64` values.
  - `Coq_Init_Nat_ltb` computes `n < m` by calling `leb(succ(n), m)`.
  - Curried wrappers are generated for both comparisons.
- Binomial-queue operations:
  - `CertiCoq_Benchmarks_lib_Binom_smash` links two singleton-shaped trees and keeps the larger key at the root.
  - `CertiCoq_Benchmarks_lib_Binom_carry` inserts/carries a tree through a digit list, using `Leaf` as an empty digit.
  - `CertiCoq_Benchmarks_lib_Binom_insert` wraps a key in a single-node tree and delegates to `carry`.
  - `CertiCoq_Benchmarks_lib_Binom_insert_list` folds `insert` over a generated list of keys.
  - `CertiCoq_Benchmarks_lib_Binom_make_list` recursively constructs a descending/ascending generated list shape by repeated natural elimination and consing numeric values.
  - `CertiCoq_Benchmarks_lib_Binom_empty` returns an empty priority queue.
  - `CertiCoq_Benchmarks_lib_Binom_join` merges two queues plus a carry tree, structurally similar to binary addition over queue digits.
  - `CertiCoq_Benchmarks_lib_Binom_merge` calls `join` with a `Leaf` carry.
  - `CertiCoq_Benchmarks_lib_Binom_find_max_` scans a queue with an existing current maximum.
  - `CertiCoq_Benchmarks_lib_Binom_find_max` finds an initial non-`Leaf` tree root and returns `Option<key>`.
  - `CertiCoq_Benchmarks_lib_Binom_unzip` converts the child chain of a heap root into a priority queue using continuation-passing style.
  - `CertiCoq_Benchmarks_lib_Binom_heap_delete_max` removes a root from a single binomial tree and returns a queue of its children.
  - `CertiCoq_Benchmarks_lib_Binom_delete_max_aux` partitions the queue around a target maximum key.
  - `CertiCoq_Benchmarks_lib_Binom_delete_max` combines `find_max`, `delete_max_aux`, and `join` to return the maximum and the remaining queue.
  - Each major operation in this chunk also has a `__curried` wrapper that allocates nested closures.
- Main entry visible in this chunk:
  - `CertiCoq_Benchmarks_lib_Binom_main` begins at line 864.
  - Lines 865-1341 start `let a = insert_list(make_list(<huge nested __nat_succ expression>, ...), ...)`.
  - The line range contains 474 visible `__nat_succ` calls inside this unfinished expression, but the full literal and the remainder of `main` are outside this chunk.

## Control Flow

- The generated helper macros encode source-language eliminators as ordinary Rust expression blocks:
  - `__nat_elim!` binds a predecessor only in the successor branch.
  - `__pos_elim!`, `__Z_elim!`, and `__N_elim!` branch on primitive numeric encodings and bind generated identifiers for branch bodies.
  - `__pair_elim!` destructures a tuple and evaluates a generated body expression.
- `Coq_Init_Nat_leb` is structurally recursive on two `u64` Peano values. It returns true for zero left operand, false for successor-left/zero-right, and recurses on both predecessors otherwise.
- `Coq_Init_Nat_ltb` is a thin control-flow wrapper over `leb`.
- `smash` performs nested pattern matching:
  - Non-singleton-looking trees, represented by a `Node` whose fourth field is itself a `Node`, return a fresh `Leaf` sentinel.
  - If either top-level input is `Leaf`, the result is a fresh `Leaf`.
  - For two singleton-shaped nodes, it compares `y < x`; true creates root `x` with child `y`, false creates root `y` with child `x`.
- `carry` walks the queue list recursively:
  - Empty queue plus a node produces a one-element queue.
  - Empty queue plus `Leaf` produces an empty queue.
  - A node digit plus node carry emits a `Leaf` digit and recursively carries `smash(t, u)` into the tail.
  - A node digit plus `Leaf` carry keeps the node and tail unchanged.
  - A `Leaf` digit consumes the incoming carry at that digit and preserves the tail.
- `insert` allocates a single-node tree with two `Leaf` children and calls `carry`.
- `insert_list` recursively consumes a list head-first, inserting each key into the accumulating queue.
- `make_list` uses nested `__nat_elim!`:
  - `n == 0` conses `0`.
  - `n == 1` conses `1`.
  - Larger values recurse on `n - 2`, consing `n` as `succ(succ(n2))`.
- `join` is the most complex local dispatcher. It recursively matches a digit from `p`, a digit from `q`, and the carry `c`, then chooses whether to emit a node digit, a `Leaf` placeholder, or a carry produced by `smash`. This is the queue merge path used by both `merge` and `delete_max`.
- `find_max_` and `find_max` scan the queue list, ignoring `Leaf` digits and comparing only node root keys with `ltb`.
- `unzip` is continuation-passing:
  - A `Node(x, t1, t2)` recurses on `t2` and wraps the continuation so that each returned queue receives a singleton node `Node(x, t1, Leaf)` consed in front.
  - `Leaf` invokes the accumulated continuation with an empty queue.
- `heap_delete_max` only unzips a node if its fourth field is `Leaf`; a node with a non-`Leaf` fourth field and a top-level `Leaf` both produce an empty queue.
- `delete_max_aux` recursively scans for the tree whose root key is not less than the known maximum:
  - Trees with root `x < m` are rebuilt onto the first returned queue while recursion continues.
  - The first tree whose root is maximal emits a queue with a `Leaf` placeholder at its digit position and a second queue containing its deleted-root children.
  - Existing `Leaf` digits are rebuilt into the first returned queue.
- `delete_max` first obtains the maximum key. If absent, it returns `None`; otherwise it destructures the pair from `delete_max_aux`, joins the retained queue with the deleted-root children, and returns `Some((m, merged_queue))`.
- `CertiCoq_Benchmarks_lib_Binom_main` has not reached an executable branch point inside this chunk. The visible control flow is parser-level nesting: a single enormous successor expression used as the first argument to `make_list`.

## State And Data Model

- The whole implementation uses immutable, shared, leaked data:
  - Lists and trees are never mutated after construction.
  - All constructed values live for `'a` because `Program::alloc` leaks boxes.
  - Closures also leak via `Program::closure`.
- `PhantomData` carries generated lifetime/type structure without runtime state.
- Queue state is represented as a linked list of tree digits:
  - `nil` is an empty queue/tail.
  - `cons(_, tree, tail)` stores a digit.
  - `Leaf` is overloaded as both an empty tree and an empty queue digit sentinel.
- Tree state is encoded in `Node(_, key, left, right)`:
  - The queue operations generally treat a valid root tree as a `Node` whose fourth field is `Leaf`.
  - Several operations return empty results when they encounter a `Node` with a non-`Leaf` fourth field, which appears to be a generated invariant check or unreachable-case translation rather than conventional Rust error handling.
- Key state is plain `u64`, but comparison is intentionally routed through recursive Peano eliminators.
- Pair state is plain Rust tuple state wrapped in generated helper names.
- Continuation state in `unzip` is a chain of leaked `Fn` trait objects. Each recursive step captures `self`, the current key/child fields, and the previous continuation.
- `main` state is only partially visible. It starts building a queue `a` from a generated list whose length/maximum input value is encoded as a massive nested chain of `__nat_succ` calls.

## Dependencies

- Standard library dependencies:
  - `std::marker::PhantomData` for generated lifetime/type markers.
  - `std::convert::TryFrom` inside signed integer conversion helpers.
  - `Box::new` and `Box::leak` for arena-like allocation by leaking.
  - `Option`, tuples, primitive integer checked arithmetic, and `Fn` trait objects.
- Internal helper dependencies:
  - All binomial operations depend on `Program::alloc`.
  - Curried APIs depend on `Program::closure`.
  - `smash`, `find_max_`, and delete paths depend on `Coq_Init_Nat_ltb`, which depends on `Coq_Init_Nat_leb` and `__nat_succ`.
  - `carry`, `join`, and `delete_max` depend on `smash`.
  - `insert` depends on `carry`.
  - `insert_list` depends on `insert`.
  - `merge` and `delete_max` depend on `join`.
  - `heap_delete_max` depends on `unzip`.
  - `delete_max_aux` depends on `heap_delete_max` and `__pair_elim!`.
  - `delete_max` depends on `find_max`, `delete_max_aux`, `join`, and `__pair_elim!`.
- Test harness dependencies outside this visible API:
  - Because this is a Rust UI test, the actual validation depends on rustc parsing, lowering, type checking, and build-pass behavior for this oversized generated source.
  - Later lines of the same file must close `main`, define the file-level benchmark wrapper, and provide `fn main()` for the build-pass test.

## Risks And Edge Cases

- Parser stress is the central risk: line 864 onward creates a huge nested expression with hundreds of visible `__nat_succ(` calls before this chunk ends. The test exists to ensure rustc handles such generated syntax gracefully.
- Runtime recursion is intentionally naive:
  - `Coq_Init_Nat_leb` recurses once per Peano predecessor.
  - `Coq_Init_Nat_ltb` performs a checked successor before comparing.
  - `make_list`, `insert_list`, queue scans, carries, joins, and unzip all recurse over generated structures.
  - Very large inputs can overflow the call stack at runtime even if parsing/building succeeds.
- Arithmetic helpers can panic:
  - `__nat_succ`, `__pos_onebit`, and `__pos_zerobit` unwrap checked arithmetic.
  - `__Z_frompos`/`__Z_fromneg` unwrap `i64::try_from`; `__Z_fromneg` also unwraps `checked_neg`.
- Memory is intentionally leaked. Every allocated list node, tree node, sentinel leaf, and closure is never freed. This is acceptable for a compile/build-pass stress test but would be unsuitable for repeated production execution.
- Several control paths silently return empty `Leaf`/`nil` structures for malformed tree shapes instead of signalling errors. These cases likely correspond to impossible Gallina constructors or generated exhaustiveness artifacts, but any caller that constructs invalid trees could get lossy results.
- `Leaf` has multiple roles, so correctness depends on callers preserving queue-digit and tree-shape conventions. Misusing a `Leaf` as a real tree value can cause insert/merge/delete operations to drop data.
- `hint_app` erases no behavior but can hide where dynamic dispatch occurs. Continuation application in `unzip` goes through `&dyn Fn`, which makes the generated control flow less direct than ordinary function calls.
- Lifetimes are tied to `&'a self`; because values are leaked, references can outlive ordinary lexical allocation expectations. The pattern relies on the `Program` receiver lifetime being broad enough for all returned structures.
- The curried wrappers allocate nested closures for APIs that are also directly callable. If used heavily, they compound the leak and dynamic-dispatch overhead.
- The chunk boundary itself is inside a parenthesized expression. Any per-chunk parser analysis must not assume line 1341 ends a complete Rust expression, statement, block, or function.

## Unresolved Cross-Chunk References

- `CertiCoq_Benchmarks_lib_Binom_main` starts at line 864 but is not complete by line 1341. The first argument to `CertiCoq_Benchmarks_lib_Binom_make_list` is still inside nested `__nat_succ(` calls at the chunk boundary, so the actual generated numeric value, the remaining `make_list` arguments, and the later `main` logic must be resolved in subsequent chunks.
- The visible `let a = ...` binding in `CertiCoq_Benchmarks_lib_Binom_main` has no visible initializer terminator or later uses in this chunk.
- The source file has 4907 lines, so file-level wrappers after `Program`'s large benchmark body are outside this chunk. The `CertiCoq_Benchmarks_tests_binom` wrapper and top-level Rust `main` are not visible here.
- Helper macros for positive integers, signed integers, naturals, boolean operators, and curried forms are defined in this chunk but have little or no visible use before line 1341. Their actual usage, if any, must be confirmed in later chunks or in generated code paths outside this range.
- The build-pass assertion depends on all parentheses from the huge `__nat_succ` chain closing correctly after this chunk. The correctness of that syntax cannot be proven from lines 1-1341 alone.
