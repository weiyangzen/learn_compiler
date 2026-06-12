# Research: sources/gcc/gcc/config/loongarch/loongarch-cpu.h

## Purpose
This header declares the public interface for LoongArch native CPU detection. It allows other LoongArch target components to trigger CPUCFG caching, resolve native architecture/tuning presets, and query the probed processor ID.

## Important APIs/data structures
- `void cache_cpucfg(void)`: populates the internal CPUCFG cache.
- `void fill_native_cpu_config(struct loongarch_target *tgt)`: updates a target configuration with hardware-derived native values.
- `uint32_t get_native_prid(void)`: returns the cached processor ID.
- `const char *get_native_prid_str(void)`: returns the processor ID formatted as an 8-digit hexadecimal string.
- Includes `loongarch-def.h`, so users get `struct loongarch_target` and the shared target-property types.

## Control flow
The header itself contains no executable logic. Its control-flow significance is contractual: callers are expected to invoke `fill_native_cpu_config()` when native resolution is required, and may optionally call `cache_cpucfg()` or the PRID accessors when they need direct hardware identity information.

## Dependencies
- `system.h` for integer and runtime support declarations.
- `loongarch-def.h` for `struct loongarch_target` and related enums/structures.
- The implementation lives in `loongarch-cpu.cc`.

## Integration points
- Serves as the bridge between native CPU probing code and the rest of the LoongArch backend/driver logic.
- Makes PRID retrieval reusable without exposing the implementation’s `cpucfg_cache` array directly.
- Keeps callers coupled to the shared target model in `loongarch-def.h`, not to implementation-specific structures.

## Risks
- The interface exposes mutable native-configuration behavior without documenting side effects on shared preset tables; users must understand that `fill_native_cpu_config()` is not a pure query.
- `get_native_prid()` and `get_native_prid_str()` assume the cache has already been populated; callers that skip the probing path could observe default zero data.

## Test/build signals
- The small API surface means build failures would usually indicate mismatched declarations after implementation changes.
- Tests that exercise `-march=native` or consume PRID diagnostics rely on these declarations to keep the probing code reachable from the option layer.
