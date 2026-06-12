# Research: sources/gcc/gcc/asan.h

## Purpose

`asan.h` is the public middle-end interface for GCC's AddressSanitizer, HWAddressSanitizer, and memory-tagging support. It publishes the instrumentation entry points, shared constants, small policy helpers, and global state that other compiler subsystems use while expanding stack variables, rewriting internal functions, or querying sanitizer mode.

## Important APIs and data structures

- ASan function hooks:
  - `asan_function_start`, `asan_finish_file`, `asan_emit_stack_protection`, `asan_emit_allocas_unpoison`.
  - `asan_protect_global`, `asan_dynamic_init_call`, `asan_memfn_rtl`.
  - `asan_expand_check_ifn`, `asan_expand_mark_ifn`, `asan_expand_poison_ifn`.
- HWASAN/MTE hooks:
  - `hwasan_record_frame_init`, `hwasan_record_stack_var`, `hwasan_emit_prologue`, `hwasan_emit_untag_frame`.
  - `hwasan_frame_base`, `hwasan_get_frame_extent`, `hwasan_maybe_emit_frame_base_init`.
  - `hwasan_current_frame_tag`, `hwasan_increment_frame_tag`, `hwasan_truncate_to_tag_size`.
  - `gate_hwasan`, `gate_memtag`, `memtag_sanitize_*`, `hwassist_sanitize_*`.
- Shared globals:
  - `asan_shadow_set`: alias set used for shadow-memory accesses.
  - `asan_used_labels`, `asan_handled_variables`: per-function sets shared with stack and scope instrumentation.
- Constants and enums:
  - Shadow layout constants (`ASAN_SHADOW_SHIFT`, `ASAN_SHADOW_GRANULARITY`).
  - Stack redzone magic bytes and frame magic constants.
  - `asan_check_flags` and `asan_mark_flags`.
- Inline helpers:
  - `asan_red_zone_size`, `asan_var_and_redzone_size`.
  - `asan_intercepted_p`, `asan_sanitize_use_after_scope`, `asan_protect_stack_decl`, `sanitize_flags_p`.

## Control flow

- The header itself contains no pass logic, but it encodes the decision points that callers follow:
  - Front ends or option parsing may call `set_asan_shadow_offset` and `set_sanitized_sections`.
  - pass and expansion code uses `gate_hwasan`, `gate_memtag`, `asan_sanitize_stack_p`, `hwasan_sanitize_stack_p`, and `memtag_sanitize_stack_p` to decide which instrumentation path to run.
  - cfgexpand and stack-layout code query `asan_var_and_redzone_size`, `asan_protect_stack_decl`, and HWASAN frame helpers while materializing stack objects.
  - GIMPLE lowering code tests `asan_mark_p` and expands the corresponding internal functions through the declarations exposed here.

## Dependencies

- GCC core types are assumed from includers: `tree`, `rtx`, `gimple_stmt_iterator`, `function`, `basic_block`, `hash_map`, `hash_set`.
- Inline helpers depend on global compiler flags and hooks such as `flag_sanitize`, `flag_sanitize_address_use_after_scope`, `targetm.memtag`, and builtin enumerators.
- `asan_intercepted_p` depends on `enum built_in_function` values matching libasan/libhwasan interceptor support.

## Integration points

- Consumed by `asan.cc` itself plus stack expansion, sanitizer optimization, and any pass that needs to recognize or build ASan/HWASAN internal functions.
- Serves as the contract between generic GCC middle-end code and target-specific memtag hooks exposed under `targetm.memtag`.
- Encodes ABI-sensitive shadow/tag constants that must remain aligned with the runtime libraries.

## Risks

- The header mixes API declarations with policy-bearing inline helpers; changing one of the predicates can silently alter instrumentation reach across many call sites.
- Comments explicitly note ABI coupling for HWASAN tag values and memtag hooks, so accidental constant changes would desynchronize compiler and runtime.
- `asan_intercepted_p` embeds a manually curated builtin allowlist; if runtime interceptors change upstream and this list does not, GCC can double-instrument or miss optimized intercept paths.

## Test/build signals

- Inline `gcc_checking_assert` use in helpers like `sanitize_flags_p` shows this header is intended to participate in checking builds.
- The declarations expose both user-space and kernel sanitizer paths, which implies build/test coverage across multiple sanitizer flag combinations.
- The presence of `IFN_ASAN_MARK_FLAGS` and expansion entry points signals that generated GIMPLE internal-function tests are part of the expected validation surface.
