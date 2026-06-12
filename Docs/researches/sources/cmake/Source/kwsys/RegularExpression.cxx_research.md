# Research: sources/cmake/Source/kwsys/RegularExpression.cxx

## Purpose
This file implements the kwsys `RegularExpression` engine: a small self-contained compiler and matcher derived from Henry Spencer’s classic NFA-style implementation, wrapped in a C++ class interface that supports compile, match/search, capture tracking, and object copying.

## Important APIs/data structures
- `RegularExpression`: owns the compiled program buffer and optimization metadata such as `regstart`, `reganch`, `regmust`, `regmlen`, and `regnpar`.
- `RegularExpressionMatch`: not defined here, but heavily integrated through `startp`, `endp`, `clear()`, and `searchstring`.
- `RegExpCompile`: helper class used only during compilation with fields `regparse`, `regnpar`, `regcode`, `regsize` and methods `reg`, `regbranch`, `regpiece`, `regatom`, `regnode`, `regc`, `reginsert`, `regtail`, `regoptail`.
- `RegExpFind`: helper class used only during matching with fields `reginput`, `regbol`, `regstartp`, `regendp`, `regreject` and methods `regtry`, `regmatch`, `regrepeat`.
- Bytecode opcodes/macros:
  - opcodes like `BOL`, `EOL`, `ANY`, `ANYOF`, `ANYBUT`, `BRANCH`, `EXACTLY`, `STAR`, `PLUS`, `OPEN`, `CLOSE`, `END`
  - traversal macros `OP`, `NEXT`, `OPERAND`

## Control flow
Object copy and assignment perform deep copies of the compiled program buffer and reconstruct `regmust` as an offset into the new allocation. Equality compares bytecode content; `deep_equal` also requires identical last-match capture pointers.

`RegularExpression::compile` is a two-pass compiler. First it parses with `regcode` set to a dummy location so the helper methods only accumulate `regsize` and validate syntax. If successful and under the 65535-byte pointer-offset limit, it allocates `program`, reruns the same parse to emit actual bytecode, clears previous match state, and then derives optimization metadata:
- `regstart`: first mandatory literal character if obvious
- `reganch`: whether the pattern is anchored at beginning of line
- `regmust`/`regmlen`: longest literal substring that must appear, used when the pattern begins with an expensive construct

The recursive-descent compiler recognizes branches (`|`), concatenation, postfix quantifiers (`*`, `+`, `?`), character classes, grouping, anchors, wildcard, escapes, and runs of literal text. It lowers them into a linear bytecode with relative “next” offsets and special branch/back nodes rather than an AST.

`RegularExpression::find` validates the compiled program, applies the `regmust` prefilter if available, sets the logical beginning-of-line and optional zero-length rejection point based on options, and then either tries one anchored match or scans candidate positions. If `regstart` is known it uses `strchr` to skip directly to candidate starting characters.

`RegExpFind::regtry` resets all capture slots and invokes `regmatch` from the first opcode after the magic byte. `regmatch` walks the bytecode iteratively for simple opcodes and recursively for group boundaries and branch alternatives. Quantifiers `STAR` and `PLUS` use greedy repetition via `regrepeat` plus backtracking against the following node. Success at `END` may still be rejected when `NONEMPTY_AT_OFFSET` disallows a zero-length match at the search start.

## Dependencies
- kwsys glue: `kwsysPrivate.h`, `RegularExpression.hxx`.
- Standard C/C++ headers: `cstdio`, `cstring`.
- No dependency on external regex libraries; the engine is fully self-contained.

## Integration points
- The class’s public behavior is defined by `RegularExpression.hxx`; this `.cxx` file is the full implementation backing any CMake/kwsys code that uses legacy kwsys regex matching.
- `RegularExpressionMatch` capture arrays are populated directly by pointer assignment during recursive open/close opcode handling, so consumers receive substring bounds without extra copying.
- Search options such as `BOL_AT_OFFSET` and `NONEMPTY_AT_OFFSET` are integrated directly into the matcher through `regbol` and `regreject`.

## Risks
- This is a legacy custom regex engine with hand-written parser, bytecode emitter, and backtracking matcher; maintenance changes require care because representation invariants are implicit.
- Errors are reported by `printf` and boolean failure rather than structured diagnostics or exceptions, which makes misuse harder to diagnose in library consumers.
- Capture state is pointer-based into the searched string, so stale `RegularExpressionMatch` data depends on the searched buffer lifetime.
- The engine supports only its own feature subset; users expecting modern POSIX/PCRE semantics may encounter subtle incompatibilities.
- Deep recursion can occur through nested groups/branches during matching or compilation.

## Test/build signals
- The file contains explicit compile-time and runtime sanity checks such as magic-byte validation, expression-size limits, and corruption diagnostics, which suggests defensive behavior is relied on in lieu of external parser validation.
- The two-pass compiler and longest-literal optimization indicate performance-sensitive use, so benchmark or behavior regressions would likely show up in search-heavy CMake codepaths.
- There is a Clang analyzer-only initialization branch, which is a signal that static analysis is part of the expected maintenance workflow.
