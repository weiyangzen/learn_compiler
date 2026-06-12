# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.14/in_channel.mli

## Purpose
Introduces the versioned input-channel API with open/close, positional IO, safe option-returning reads, and resource brackets.

The signature declares 2 type definition(s), 0 exception(s), 0 nested module or module-type item(s), 20 value/external entry point(s), and 0 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `open_bin` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `open_text` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `with_open_bin` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `seek` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `input_line` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `really_input` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `input_all` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `stdin` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type t`, `type open_flag`.

## Control Flow
The module brackets file opening and closing, then exposes pull-based reads, positional seeks, and option-returning exact-read helpers that encode EOF in the result.

## Dependencies
- Channel IO types (`in_channel`/`out_channel`)
- `bytes` buffers for mutable binary/text payloads
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.14` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.
- Bracketed resource helpers (`with_open_*`) are intended to integrate with higher-level code that wants automatic channel closure around a callback scope.

## Risks
- IO functions can fail on missing files, permissions, short reads, or encoding/binary-mode mismatches.
- Resource ownership matters: callers must not escape channels outside `with_open_*` lifetimes unintentionally.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.14/in_channel.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.14` surface expected by `stdcompat`.
- The file is a pure signature surface with no inline implementation clues, so confidence must come from downstream type-checking and behavioral tests of modules that implement or wrap it.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
