# Research: sources/gcc/gcc/rust/checks/errors/feature/contrib/Makefile

## Purpose
This makefile regenerates `rust-feature-defs.h`, the feature definition table consumed by the feature-gating code. It automates fetching Rust upstream data, parsing it, formatting the generated header, and installing the result.

## Important APIs/Data Structures
- Output target: `../rust-feature-defs.h`.
- Intermediate products: `build/parse.c`, `build/parse.h`, `build/scan.c`, `build/scan.h`, `build/feature-extract`, and `build/download.rs`.
- Uses `YACC`, `LEX`, `CC`, and `clang-format`.

## Control Flow
- `all` depends on the generated header.
- The parser and lexer are built from `parse.y` and `scan.l`.
- `fetch` downloads Rust feature source fragments into `build/download.rs`.
- `feature-extract` parses the downloaded Rust macro invocations and prints GCC macro definitions.
- The header is assembled from `copyright-stub.h`, generated output, and formatting, then moved into place.

## Dependencies
- Shell tools, yacc/bison, lex/flex, a C compiler, `wget`, `sed`, and `clang-format`.
- Uses a repository clang-format configuration outside the local folder.

## Integration Points
- Produces the header included by `rust-feature.h` and `rust-feature.cc`.
- `regen` is the convenience wrapper that invokes this makefile.

## Risks
- Tied to a specific upstream Rust source shape and macro format.
- Build reproducibility depends on external network availability and toolchain presence.

## Test/Build Signals
- Successful creation of `rust-feature-defs.h` is the main build signal.
- `clean` and `clean-all` support regeneration workflows and debugging stale artifacts.
