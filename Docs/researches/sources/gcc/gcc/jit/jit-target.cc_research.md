# Research: sources/gcc/gcc/jit/jit-target.cc

## Purpose
This source implements the JIT frontend’s runtime interface to target-specific metadata. It initializes JIT target hooks and populates or transfers a `target_info` object tied to the active playback context.

## Important APIs/data structures
- `jit_target_init()`: asks `targetjitm` to register CPU target info.
- `jit_add_target_info(const char *key, const char *value)`: inserts key/value pairs into `target_info::m_info`.
- `jit_target_set_arch(const std::string &arch)`: records the active architecture string.
- `jit_target_add_supported_target_dependent_type(enum gcc_jit_types)`: records target-dependent types supported by the backend.
- `jit_get_target_info()`: transfers ownership of the active playback context’s `target_info`.
- `target_info::has_target_value(...)`: query helper for stored key/value sets.

## Control flow
All entrypoints assert that `gcc::jit::active_playback_ctxt` exists, then reach through it to mutate or move the current `target_info`. Initialization calls the target hook `targetjitm.jit_register_cpu_target_info()`, which is expected to invoke `jit_add_target_info` repeatedly. Query flow is simple unordered-map lookup followed by set membership testing.

## Dependencies
- GCC backend headers: `tree.h`, `memmodel.h`, `fold-const.h`, `diagnostic.h`, `stor-layout.h`, `tm.h`, `tm_p.h`, `target.h`, `calls.h`.
- JIT playback and target contracts: `jit-playback.h`, `jit-target.h`.
- Standard library helpers: string and algorithm headers enabled via `INCLUDE_STRING` and `INCLUDE_ALGORITHM`.

## Integration points
- Binds target hook execution to JIT playback state through `active_playback_ctxt`.
- Supplies data consumed by public `get_target_info`-style API surfaces.
- Depends on `targetjitm`, whose shape is generated from `jit-target.def`.

## Risks
- Global `active_playback_ctxt` coupling means these functions are not independently safe and rely on correct playback lifecycle.
- The `m_info` map uses C-string keys and values; correctness depends on pointer lifetimes remaining valid beyond insertion.
- Duplicate insertion policy keeps the first key and accumulates values, which may hide ordering or override expectations.

## Test/build signals
- Heavy dependence on GCC backend headers indicates this is exercised only in full compiler/JIT builds.
- Assertions on active playback context show the code expects debug or checked builds to catch sequencing bugs early.
- Functional testing would need target-info retrieval during compilation on multiple architectures or targets.
