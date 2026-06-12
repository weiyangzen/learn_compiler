# Research: sources/gcc/gcc/diagnostics/client-data-hooks.h

## Purpose
Defines the abstract hook surface through which a diagnostics context asks its client for extra metadata, especially SARIF-oriented versioning, logical-location, plugin, and language information.

## Important APIs/Data Structures
`client_data_hooks` is the core interface with virtual methods for version info, logical-location manager access, current logical location, SARIF source language lookup, and SARIF invocation property injection. `client_data_hooks_decorator` provides null-safe delegation to an optional wrapped implementation. `client_version_info` and `client_plugin_info` abstract tool and plugin metadata, with a nested `plugin_visitor` callback.

## Control Flow
`diagnostics::context` owns one `client_data_hooks` instance. During output, sinks can query the context for hooks, then ask for current logical locations, tool/plugin version details, or extra SARIF properties. The decorator lets callers layer behavior while falling back to an underlying provider or to null defaults.

## Dependencies
Depends on `diagnostics/logical-locations.h`, forward declarations for `sarif_object`, and standard C++ ownership via `std::unique_ptr`.

## Integration Points
`context::get_logical_location_manager` and `context::set_client_data_hooks` use this interface directly. SARIF sinks are the obvious consumer for tool metadata, invocation properties, and per-file language mapping. `make_compiler_data_hooks()` is the compiler-side factory tying the generic diagnostics API to GCC frontend/runtime state.

## Risks
The contract is cross-layer and mostly virtual, so incorrect client implementations can silently degrade SARIF richness or logical-location accuracy. There is also an invariant in comments: a non-null current logical location implies a non-null manager.

## Test/Build Signals
No selftests live here. The strongest build signal is that the header is intentionally interface-only and used by context dumping and SARIF-related code paths, so regressions likely surface via SARIF output or logical-location tests elsewhere.
