# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/pprint.ml

## Purpose
This module is Menhir’s pretty-printing engine, adapted from Daan Leijen’s `PPrint`. It defines a document algebra, rendering algorithms for channels and buffers, and higher-level combinators for layout and value rendering.

## Important APIs/Data Structures
- `type document` includes `Empty`, `Char`, `String`, `Blank`, `IfFlat`, `HardLine`, `Cat`, `Nest`, `Group`, `Column`, and `Nesting`.
- `module type OUTPUT` abstracts primitive output operations; `ChannelOutput` and `BufferOutput` implement it.
- `module type RENDERER` exposes `pretty` and `compact`; `Renderer(Output)` is the implementation functor.
- User-level constructors/combinators include `(^^)`, `group`, `nest`, `break`, `words`, `align`, `surround`, `seq1`, `seq2`, and operator aliases under `Operators`.
- `VALUE_REPRESENTATION` and `ML` provide pretty-printed source representations for ordinary OCaml values.

## Control Flow
- `pretty` initializes an abstract machine state and calls `run`, which interprets document constructors while tracking indentation, current column, flattening mode, and speculative output.
- `Group` introduces a choice point: try flattened output first, buffer it, and backtrack on width/ribbon overflow.
- `shift` is the main progression step; it also detects flattening success and performs a Prolog-like cut by committing buffered output and discarding the choice stack.
- `compact` performs a simpler, no-backtracking traversal that always respects line breaks literally.
- Higher-level combinators build structured documents without rendering immediately.

## Dependencies
- Opens `Stdcompat`.
- Uses `Buffer`, standard channels, `Printf`, and `classify_float`/formatting primitives for the `ML` value printer.
- The algorithm is otherwise self-contained and reusable.

## Integration Points
- Other Menhir modules can build structured documents independently of output target, then render either to files or buffers.
- The `ML` representation layer is useful for code generation or debug dumping where OCaml-like syntax is desired.
- `Channel` and `Buffer` make the same layout engine available to both streaming printers and string-producing utilities.

## Risks
- `HardLine` is illegal in flattening mode; misuse depends on caller discipline and internal assertions.
- The algorithm uses mutable state and buffered speculative execution, so invariants around stack emptiness and output buffering are central to correctness.
- Comments note compatibility and deprecated aliases, implying legacy consumers may depend on older behavior.

## Test/Build Signals
- The implementation contains explicit invariants about stack height, buffered output, and flattening transitions.
- Width/ribbon handling and backtracking logic suggest this module is tested implicitly by all generated-printer output quality.
- `Buffer` and `Channel` dual renderers indicate practical use in both diagnostics and code generation paths.
