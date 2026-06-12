# Research: sources/gcc/gcc/tree-diagnostic-sink-extensions.h

## Purpose
This header declares the compiler-side extension factory used to attach GCC-specific diagnostic sink extensions, currently including CFG capture support. It is the narrow ABI boundary between generic diagnostics sinks and compiler-aware extensions implemented in tree diagnostic code.

## Important APIs/Data Structures
- `compiler_extension_factory : public gcc_extension_factory`
- Overridden API:
  - `std::unique_ptr<diagnostics::sink::extension> make_cfg_extension(diagnostics::sink &sink) const`
- The base type comes from `opts-diagnostic.h`, which owns the singleton factory hook used by diagnostics initialization.

## Control Flow
- `tree_diagnostics_defaults` installs a singleton instance of this factory into `gcc_extension_factory::singleton`.
- When a sink needs an extension for CFG capture, it dispatches through the factory interface.
- The implementation in `tree-diagnostic-cfg.cc` returns a sink extension that subscribes to pass events and emits digraphs.

## Dependencies
- `opts-diagnostic.h` for `gcc_extension_factory`.
- Forward-declared/indirect diagnostics sink interfaces exposed through the included diagnostics headers in the wider build.

## Integration Points
- Declared here, instantiated as a static singleton in `tree-diagnostic.cc`, and implemented in `tree-diagnostic-cfg.cc`.
- Provides the handshake that lets generic sink code remain GCC-agnostic while still enabling compiler CFG enrichment.

## Risks
- This header is intentionally small, so ABI drift matters: any mismatch between the declared override and the base class contract will surface at compile or link time.
- Because the factory is singleton-driven, multiple competing initializers in the same process could override each other if GCC’s diagnostics setup order changes.

## Test/Build Signals
- Build signal: any compile or link failure around `make_cfg_extension` usually means the declaration here no longer matches the implementation or base interface.
- Runtime signal: absence of CFG attachments in sinks despite `tree_diagnostics_defaults` running would point at factory wiring through this header and its implementation chain.
