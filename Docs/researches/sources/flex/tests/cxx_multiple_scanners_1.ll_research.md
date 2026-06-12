# Research: sources/flex/tests/cxx_multiple_scanners_1.ll

## Purpose
This file defines the first of two independent C++ scanners used to prove that flex can generate multiple lexer classes with distinct prefixes and start-condition stacks in one program.

## Important APIs / Data Structures
Important elements are `%option prefix="S1_"`, start conditions `ON` and `OFF`, and stack APIs `yy_push_state` / `yy_pop_state`. The scanner returns small integer codes rather than printing tokens.

## Control Flow
In `INITIAL`, the lexer returns `10` for `on` after pushing `ON`, `11` for `off` after pushing `OFF`, and `12` for any other character. In state `ON`, any next character pops the state and returns `13`; in `OFF`, any next character pops and returns `14`.

## Dependencies
The file includes `config.h` and depends on flex C++ generation with prefixed symbols. It is meant to be linked with `cxx_multiple_scanners_2.ll` and the shared main program.

## Integration Points
Its main integration point is `cxx_multiple_scanners_main.cc`, which instantiates `S1_FlexLexer` and `S2_FlexLexer` concurrently. The distinct prefix ensures generated class and symbol names do not collide.

## Risks
The scanner does not validate emitted return codes in this file itself, so failures may only appear as wrong control flow in the combined harness. The state logic is also intentionally shallow, exercising only one-character stays in secondary states.

## Test / Build Signals
Build success proves prefixed C++ scanner generation works. Runtime success in the harness demonstrates that this scanner’s state stack remains isolated from the second scanner’s state.
