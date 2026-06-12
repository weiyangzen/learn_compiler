# Chunk Research: chunk_c7970fbe661f_0001

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/isl-noexceptions.h`
Line range: 1-6891

## Scope

This chunk is the opening 6,891 lines of a generated checked C++ binding header for isl. It starts the `ISL_CPP_CHECKED` include guard, introduces the `isl` namespace, defines lightweight status wrappers, imports the C isl headers used by the wrapper layer, forward-declares all wrapper classes, declares the full class surface for the generated bindings, and begins the inline method implementations.

The visible implementations cover `isl::aff`, `isl::aff_list`, `isl::ast_build`, `isl::ast_expr`, `isl::ast_expr_id`, `isl::ast_expr_int`, `isl::ast_expr_op`, and most small `ast_expr_op_*` subclasses through the start of `isl::ast_expr_op_le`. The range ends in the middle of `operator<<` for `ast_expr_op_le`, so the chunk is not a standalone syntactic unit.

## APIs And Types Defined

- Header setup: `ISL_CPP_CHECKED`, `ISLPP_STRINGIZE`, and `ISLPP_ASSERT` are defined. `ISLPP_ASSERT` reports to `stderr` and calls `abort()`.
- Error/status wrappers: `checker`, `boolean`, `ctx`, `stat`, `size`, and `enum class dim` wrap `isl_bool`, `isl_ctx *`, `isl_stat`, `isl_size`, and `isl_dim_type` values.
- Ownership helpers: each generated pointer wrapper has `manage(__isl_take T *)` and `manage_copy(__isl_keep T *)` declarations, with implementations visible for `aff`, `aff_list`, `ast_build`, and AST expression classes in this chunk.
- RAII object wrappers: declarations are visible for all generated wrapper classes, including affine expressions, AST nodes, maps, sets, spaces, schedules, union maps/sets, values, lists, and specialized schedule/AST subtypes.
- Subtype APIs: `ast_expr`, `ast_expr_op`, `ast_node`, and `schedule_node` declare template `isa<T>()` and `as<T>()` helpers. In this chunk, `ast_expr` and `ast_expr_op` implementations compare C enum type tags and construct subtype wrappers from copied pointers.
- Stream output APIs: `operator<<` implementations are visible for `aff`, `aff_list`, `ast_expr`, `ast_expr_id`, `ast_expr_int`, `ast_expr_op`, and `ast_expr_op_access` through `ast_expr_op_gt`; `ast_expr_op_le` output starts at the boundary.

The declared wrapper classes follow a common API pattern: default constructor, copying constructor, pointer-taking protected constructor, copy-and-swap assignment, destructor, `copy()`, `get()`, `release()`, `is_null()`, `ctx()`, plus object-specific methods that mirror C isl APIs. `copy() && = delete` prevents accidental copying from temporaries through a raw pointer.

## Control Flow

Most control flow is generated delegation to the C isl API:

- Methods that produce transformed isl objects call `copy()` on `*this`, call `release()` on consumed arguments, pass those raw pointers into the corresponding `isl_*` C function, and return `manage(res)`.
- Methods that expose borrowed data call `get()` and use `manage()` only when the C API returns a newly owned pointer.
- Many overloads promote narrower objects into richer wrappers before delegating, for example `aff` delegates many operations through `multi_aff` or `pw_aff`, and string overloads allocate `isl::id(ctx(), name)` before calling the id-based overload.
- List `foreach` methods use a local `fn_data` struct and a non-capturing lambda trampoline. The callback wraps the raw C element with `manage(...)`, invokes the user `std::function`, and returns `stat::release()` as `isl_stat`.
- `ast_build::set_at_each_domain` copies the build object, stores callback state in a `std::shared_ptr`, installs an isl C callback, and returns the modified copy. `ast_build::release()` refuses to release objects with persistent callbacks by calling `isl_die`.
- `as<T>()` checks `isa<T>().is_false()` and calls `isl_die(..., return T())` on subtype mismatch.
- String conversion and stream output call `isl_*_to_str` or `isl_ast_expr_to_C_str`, check for null in stream output, write to the `ostream`, and free the C string.

There is no exception-based control flow despite the file name. Error values are represented through checked wrapper objects, null object pointers, `isl_die`, `ostream` badbit, or aborting assertions.

## State And Data Effects

- Each RAII wrapper stores one raw `isl_*` pointer named `ptr`, initialized to `nullptr`. Destructors free non-null pointers with the matching `isl_*_free`.
- Copy construction increments isl references through the matching `isl_*_copy`; assignment swaps raw pointers with a by-value parameter.
- `release()` transfers ownership and nulls `ptr`; callers must not use the wrapper as an owning object afterward except for null-safe operations.
- `ctx` is a non-owning wrapper around `isl_ctx *`; its `release()` only returns and nulls the stored pointer, it does not free the context.
- `boolean`, `stat`, and `size` carry `std::shared_ptr<checker>` state intended to track whether error states were inspected. The destructor assertion in `checker` and the boolean unchecked-state assertion are commented out, but `size::operator unsigned()` still asserts that the value was checked and is not an error.
- `ast_build` adds persistent callback state with `std::shared_ptr<at_each_domain_data>`. Copies share that state, and `restrict()` preserves it via `copy_callbacks(*this)`.
- `dim` maps C++ enum values directly to isl's C dimension enum constants, and methods cast it back with `static_cast<enum isl_dim_type>(type)` where needed.

## Dependencies

- C headers: `<isl/set.h>` is included before the namespace setup, then `<isl/id.h>`, `<isl/space.h>`, `<isl/val.h>`, `<isl/aff.h>`, `<isl/map.h>`, `<isl/ilp.h>`, `<isl/constraint.h>`, `<isl/union_set.h>`, `<isl/union_map.h>`, `<isl/flow.h>`, `<isl/schedule.h>`, `<isl/schedule_node.h>`, `<isl/ast_build.h>`, and `<isl/fixed_box.h>`.
- C++ standard headers: `<stdio.h>`, `<stdlib.h>`, `<functional>`, `<memory>`, `<ostream>`, `<string>`, and `<type_traits>`.
- The generated wrappers depend on isl ownership annotations such as `__isl_take`, `__isl_keep`, and `__isl_give`, plus C functions like `isl_aff_add`, `isl_aff_free`, `isl_aff_to_str`, `isl_ast_build_set_at_each_domain`, `isl_ast_expr_get_type`, and `isl_ast_expr_op_get_type`.
- Many declarations in this chunk refer to wrapper classes whose method implementations occur in later chunks, including maps, sets, spaces, schedules, union objects, and values.
- Polly and LLVM consumers include this header as the no-exception C++ interface over the vendored isl C API.

## Risks And Invariants

- Ownership annotations are central. A wrapper method must use `copy()` for retained receivers, `release()` for consumed arguments, and `manage()`/`manage_copy()` according to whether the C API returns owned or borrowed pointers. A mismatch can leak, double-free, or leave dangling wrappers.
- Methods often accept arguments by value specifically to consume them. Passing a wrapper to such a method transfers its raw pointer into the C API and leaves the argument object null after `release()`.
- Null handling is uneven. `isa_type()` explicitly returns an error `boolean` for null objects, but many `ctx()`, `copy()`, `get()`, and C API calls assume a valid `ptr`.
- Error checking is deliberately lightweight. `boolean` and `stat` can carry isl error states; some enforcement assertions are commented out, so callers can accidentally ignore errors unless they explicitly check or convert.
- `size::operator unsigned()` requires the `size` object to have been checked first. Direct conversion without calling `is_error()` or `release()` can abort in debug/assert-enabled usage.
- Callback lifetime for `ast_build` is protected only by the wrapper-held `shared_ptr`; raw release is blocked when callbacks are installed. Any future method adding persistent callbacks must preserve this pattern.
- The subtype helpers rely on generated subtype classes exposing a private static `type` and befriending the base template. Adding a subtype without the friend/type pattern breaks `isa<T>()` and `as<T>()`.
- Stream output assumes the C `to_str` functions allocate with a compatible allocator freed by `free()`. The same pattern must be kept consistent across later operator implementations.
- The file is generated and very broad. Manual edits risk divergence from isl's C API signatures and from the overload-delegation structure used throughout this wrapper.

## Unresolved Cross-Chunk References

- The `operator<<` body for `isl::ast_expr_op_le` starts at line 6891 and continues after this chunk.
- Implementations for the remaining AST expression operator subclasses, all AST node wrappers, maps, sets, spaces, schedules, union objects, values, and the final include guard close are outside this range.
- Many declarations in this chunk call methods whose bodies are later, especially `pw_aff`, `multi_aff`, `multi_pw_aff`, `union_pw_aff`, `union_pw_multi_aff`, `map`, `set`, `space`, `val`, and schedule-related methods.
- The exact generator that produced this header is not visible here; naming, overload selection, and promotion/delegation choices should be treated as generated contracts.
- Runtime behavior of the C isl functions, including allocation failure behavior and `isl_die` policy, is defined in the isl library implementation outside this header chunk.
