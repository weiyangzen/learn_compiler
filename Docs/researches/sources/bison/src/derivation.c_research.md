# Research: sources/bison/src/derivation.c

- Purpose: Implements reference-counted derivation trees and renders them either as flat derivation strings or multi-line tree diagrams for counterexample output.
- Important APIs/data structures: `struct derivation` with `sym`, `children`, `reference_count`, `rule`, and stable `color`; sentinel `d_dot`; helpers for width/depth computation, delayed-padding output, flat/tree printers, and public constructors/renderers/lifecycle functions.
- Control flow: Construction initializes nodes with zero references; list append/prepend retain children; freeing walks reachable nodes iteratively through a queue and releases children when reference counts reach zero; printing computes widths, assigns stable color classes, and renders either nested trees with glyphs or flattened derivations/leaves.
- Dependencies: `glyphs.h`, `complain.h` for style helpers, `mbswidth`, `vasnprintf`, gnulib linked lists, and global `symbols`.
- Integration points: Counterexample generation depends on this module for both compact example strings and the styled derivation explanations that follow them.
- Risks: Output formatting is width-sensitive and depends on multibyte display widths; the sentinel dot node is intentionally never freed; correctness relies on callers respecting the reference-count protocol.
- Test/build signals: Visual output shape, stable color assignment, and leaf-only rendering are the key verification surfaces; multibyte-width handling is especially relevant for regression coverage.
