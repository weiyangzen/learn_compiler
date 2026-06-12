# Research: sources/gcc/gcc/fibonacci_heap.cc

## Purpose
`fibonacci_heap.cc` contains selftests for the templated Fibonacci heap implementation in `fibonacci_heap.h`. It is compiled only when `CHECKING_P` is enabled and validates empty heaps, insertion/extraction order, key replacement, duplicate keys, heap union, and non-primitive key types.

## Important APIs/Data Structures
- `int_heap_node_t` and `int_heap_t`: aliases for `fibonacci_node<int, int>` and `fibonacci_heap<int, int>`.
- `TEST_HEAP_N` and `TEST_CALCULATE_VALUE`: test sizing and deterministic value generation.
- `build_simple_heap`: shared helper that fills a heap and records node handles.
- Test cases: `test_empty_heap`, `test_basic_heap_operations`, `test_replace_key`, `test_duplicate_keys`, `test_union`, `test_union_of_equal_heaps`, and `test_struct_key`.
- `heap_key`: custom key type with reversed ordering semantics used to verify generic key support.
- `fibonacci_heap_cc_tests`: public selftest dispatcher for this file.

## Control Flow
When checking is enabled, `fibonacci_heap_cc_tests` runs each local test in sequence. The tests allocate heaps, insert values, inspect `empty`, `nodes`, `min_key`, and `min`, extract elements in expected order, and delete the heaps. Union tests use a shared `pool_allocator`, matching the heap implementation's allocator-sharing requirement for `union_with`.

## Dependencies
- Includes `alloc-pool.h`, `fibonacci_heap.h`, and `selftest.h`.
- Uses GCC selftest macros such as `ASSERT_TRUE` and `ASSERT_EQ`.
- Depends on `INT_MIN` as the global minimum key for delete/min-forcing behavior.

## Integration Points
- Called from the GCC selftest runner via `selftest::fibonacci_heap_cc_tests`.
- Exercises the public heap API exposed by `fibonacci_heap.h`, including allocator-aware construction.
- Serves as regression coverage for GCC users of the heap in analyzer queues, inlining, basic-block ordering, and tracing.

## Risks
- The tests are disabled outside checking builds, so production builds do not execute them.
- Test values are stack-allocated and stored by pointer; the tests rely on heap lifetimes staying inside the stack buffer lifetime.
- Union tests must keep heaps on the same allocator; using separate owned allocators would trip the implementation's checking assertion.
- `heap_key` reverses `operator<`, so failures can be counterintuitive if generic key comparison changes.

## Test/Build Signals
- Primary signal is a successful GCC checking/selftest run that reaches `fibonacci_heap_cc_tests`.
- Failures report through selftest assertions for heap size, minimum key/data, extraction order, and empty state.
- Non-checking builds should compile this file without emitting test code beyond the guarded section.
