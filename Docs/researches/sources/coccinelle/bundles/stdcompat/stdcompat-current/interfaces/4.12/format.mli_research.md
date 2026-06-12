# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.12/format.mli

## Purpose
This interface defines pretty-printing boxes, tags, formatters, and formatter backends for the OCaml 4.12 compatibility surface shipped under `stdcompat-current`. The exported surface is shaped around staged producer/consumer pipelines rather than a single scalar computation.

## Important APIs/Data Structures
- Types/data carriers: `formatter`, `geometry`, `stag`, `tag`, `formatter_out_functions`, `formatter_stag_functions`, `symbolic_output_item`, `symbolic_output_buffer`.
- Representative entry points: `kprintf`, `printf`, `sprintf`, `fprintf`, `pp_open_box`, `open_box`, `pp_close_box`, `close_box`, `pp_open_hbox`, `open_hbox`.

## Control Flow
Pretty-printing state flows through `formatter` values. Callers open boxes/tables/tags, emit tokens and breaks, and finally flush or extract buffered output. The signature shows both direct global helpers and formatter-specific `pp_*` functions, so callers can choose between process-global formatting and explicit formatter threading.

## Dependencies
Direct signature references mention `String_tag`, `Buffer`, `Output_flush`, `Output_newline`, `Output_string`, `Output_spaces`, `Output_indent`, `Seq`. Several dependencies are protocol-level rather than concrete: format strings, channels, buffers, and parser/lexer positions have to agree across module boundaries.

## Integration Points
Its primary integration role is as a version-pinned OCaml 4.12 signature inside `stdcompat`, so downstream code can compile against the expected stdlib surface even when compiler versions differ. It also integrates directly with I/O channels, buffers, strings, and typed format values, making it part of formatting/scanning pipelines rather than an isolated utility API.

## Risks
The API exposes mutation or hidden state, which raises ordering, aliasing, and reentrancy concerns compared with purely functional modules. Because only the interface is in scope here, any complexity hidden in the implementation, performance characteristics, or undocumented invariants must be validated elsewhere before depending on subtle behavior.

## Test/Build Signals
The strongest local build signal is signature compatibility: `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.12/format.mli` is an `.mli` contract under a versioned `interfaces/` tree, and this file alone exposes 9 type(s), 150 value/external declaration(s). Useful validation in this subset would be compile-time checks against callers/functor instantiations plus focused behavior tests for any exported mutation, callbacks, formatting/scanning protocol, or exception paths. No `.ml` implementation, test file, or build rule was part of the allowed input, so runtime semantics and performance must be confirmed outside this research pass.
