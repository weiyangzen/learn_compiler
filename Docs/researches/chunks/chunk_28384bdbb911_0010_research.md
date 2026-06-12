# Chunk Research: chunk_28384bdbb911_0010

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/typed_cpp.h`
Line range: 52545-52760

## Scope

This chunk is the final slice of the generated-style C++ typed isl wrapper header. It starts inside the body of `typed::union_set_list<Domain>::add(const typed::point<Domain> &el) const`, then defines the remaining `typed::union_set_list<Domain>` list operations, the `typed::val<Anonymous>` scalar value operations, and the `typed::val_list<Anonymous>` list operations. The range ends by closing `namespace typed`, closing `namespace isl`, and closing the `ISL_TYPED_CPP` include guard.

All visible methods are thin inline definitions over the untyped `isl::` C++ wrapper API. They preserve the typed facade by delegating to a base-class method, storing the untyped result in `auto res`, and constructing the corresponding `typed::...` wrapper around `res`.

## APIs And Data Defined

The visible `typed::union_set_list<Domain>` APIs are:

- Completion of `add(const typed::point<Domain> &el) const`, whose signature starts before the chunk and whose body calls `isl::union_set_list::add(el)`.
- `add(const typed::set<Domain> &el) const`, returning `typed::union_set_list<Domain>`.
- `at(int index) const`, returning `typed::union_set<Domain>`.
- `drop(unsigned int first, unsigned int n) const`, returning `typed::union_set_list<Domain>`.
- `foreach(const std::function<void(typed::union_set<Domain>)> &fn) const`, adapting each `isl::union_set` callback argument into `typed::union_set<Domain>`.
- `foreach_scc(...) const`, adapting both the `follows` edge predicate and SCC callback from untyped `isl::union_set`/`isl::union_set_list` values into typed wrappers.
- `set_at(int index, const typed::union_set<Anonymous> &el) const`, returning `typed::union_set_list<Domain>`.

The visible `typed::val<Anonymous>` APIs are:

- Constructors from `isl::ctx` plus `long`, and from `isl::ctx` plus `std::string`.
- Arithmetic and numeric transforms: `add`, `sub`, `max`, `min`, and `mod`, each overloaded for either another `typed::val<Anonymous>` or a `long`.
- Unary transforms: `ceil()`, `floor()`, and `neg()`.

The visible `typed::val_list<Anonymous>` APIs are:

- Constructors from `isl::ctx` plus capacity/count `int`, from a single `typed::val<Anonymous>`, and from `isl::ctx` plus `std::string`.
- `add(const typed::val<Anonymous> &el) const` and `add(long el) const`.
- `at(int index) const`, `drop(unsigned int first, unsigned int n) const`, and two `set_at` overloads accepting either `typed::val<Anonymous>` or `long`.
- `foreach(...) const` and `foreach_scc(...) const`, which wrap untyped `isl::val` and `isl::val_list` callback arguments before invoking the typed user callbacks.

No standalone data, constants, structs, namespaces, or macros are introduced inside this range, aside from the final namespace and include-guard closures.

## Control Flow

Most methods have straight-line control flow:

1. Call the matching `isl::union_set_list`, `isl::val`, or `isl::val_list` base method.
2. Store the result in `auto res`.
3. Return a typed wrapper constructed from that result.

The only callback-driven flow appears in `foreach` and `foreach_scc`:

- `union_set_list<Domain>::foreach` builds a lambda that receives an `isl::union_set`, converts it to `typed::union_set<Domain>`, and calls the user-provided `fn`.
- `union_set_list<Domain>::foreach_scc` builds one lambda for the boolean `follows` relation and one for the SCC visitor. The underlying `isl::union_set_list::foreach_scc` controls traversal and SCC grouping.
- `val_list<Anonymous>::foreach` and `foreach_scc` repeat the same adapter pattern for `isl::val` and `isl::val_list`.

There is no explicit branching, looping, exception handling, or error recovery in this chunk. Any iteration, index validation, parsing, allocation, and isl error handling happen inside the delegated base-class methods.

## State And Data Effects

The wrapper methods are declared `const` where they operate on existing wrapper objects. The chunk itself only creates short-lived locals (`res` and adapter lambdas). It does not mutate visible fields directly.

Semantic state is owned by the underlying isl objects inherited from `isl::union_set_list`, `isl::val`, and `isl::val_list`. These methods likely follow the isl C++ wrapper model: operations allocate or reference-count isl-managed objects and return new wrapper values rather than editing this typed wrapper in place. Constructors initialize the base object directly through member initializer lists.

Callback methods pass typed wrapper temporaries to user callbacks. Because the lambdas capture by reference, callback lifetime must remain bounded by the synchronous `isl::*::foreach*` calls; this chunk assumes the underlying API does not retain those lambdas after the call returns.

## Dependencies

- Earlier declarations in the same header define `struct Anonymous`, the `typed::union_set_list<Domain>`, `typed::val<Anonymous>`, and `typed::val_list<Anonymous>` class templates/specializations, their private constructors from `isl::*` objects, and the friend relationships that make these wrapper constructions legal.
- The implementations depend directly on `isl::union_set_list`, `isl::union_set`, `isl::val`, `isl::val_list`, and `isl::ctx` from the external isl C++ API.
- Typed element dependencies include `typed::union_set<Domain>`, `typed::basic_set<Domain>`, `typed::point<Domain>`, `typed::set<Domain>`, and `typed::union_set<Anonymous>` for union-set list operations.
- Standard library dependencies visible in signatures are `std::function` and `std::string`.
- The final `#endif /* ISL_TYPED_CPP */` depends on the include guard opened near the top of this header.

## Risks And Invariants

- Type preservation is the main invariant: every base API result must be wrapped back into the same logical typed facade, for example `typed::union_set_list<Domain>` after list edits and `typed::val<Anonymous>` after scalar arithmetic.
- The chunk starts mid-method. The visible opening brace at line 52545 belongs to the `typed::union_set_list<Domain>::add(const typed::point<Domain> &el) const` signature immediately before the requested range, so local analysis must not treat it as an anonymous block.
- `union_set_list<Domain>::set_at` accepts `typed::union_set<Anonymous>` rather than `typed::union_set<Domain>`. That weakens compile-time domain coupling for replacement elements in this visible API and should be reconciled with the declaration/generator logic in earlier chunks before assuming it is intentional.
- Index and range methods (`at`, `drop`, `set_at`) perform no local validation. Out-of-range behavior and error reporting are inherited entirely from the underlying isl wrappers.
- The callback adapters copy/wrap isl values into typed temporaries. If callers rely on reference identity, mutation through aliases, or callback retention, the behavior is governed by the underlying isl wrapper semantics, not by extra logic here.
- `foreach_scc` correctness depends on the user-provided `follows` predicate being deterministic and compatible with the underlying SCC traversal expectations. This chunk does not protect against side effects or inconsistent predicates.
- As a generated-style header tail, namespace and include-guard closure placement is an invariant. Adding code after line 52760 would be outside `namespace isl::typed` and outside `ISL_TYPED_CPP`.

## Unresolved Cross-Chunk References

- Lines immediately before this range contain the template header and function signature for `union_set_list<Domain>::add(const typed::point<Domain> &el) const`; this chunk only contains its body.
- Earlier chunks contain the declarations for all methods implemented here, including deleted alternatives such as `get_at`, numeric accessors on `val<Anonymous>`, and the non-templated `union_set_list<>` specialization.
- Earlier chunks define the private `typed` constructors from raw `isl::*` wrapper objects and the friend declarations that allow the result-wrapping pattern used throughout this range.
- Earlier chunks define the broader typed wrappers that consume `typed::val<Anonymous>` and `typed::val_list<Anonymous>`, such as affine, multi-value, and space APIs.
- The implementation details of `isl::union_set_list::foreach_scc`, `isl::val::mod`, parsing constructors from `std::string`, and all allocation/error semantics are outside this typed wrapper chunk in the external isl C++ implementation.
