# Research: sources/gcc/gcc/rust/checks/errors/feature/contrib/parse.y

## Purpose
This yacc grammar parses Rust's `declare_features!` macro contents and emits GCC macro invocations that populate `rust-feature-defs.h`.

## Important APIs/Data Structures
- Tokens come from `scan.l`: identifiers, strings, numbers, `Some`/`None`, state keywords, and edition markers.
- Grammar nonterminals include `multi_database`, `database`, `entry_list`, `entry`, `issue`, `edition`, and `reason`.
- `UNWRAP_OPT_STR` expands optional fields into `*_SOME(...)` or `*_NONE` macro fragments.

## Control Flow
- The parser accepts one or more parenthesized feature databases.
- Each `entry` branch handles one Rust feature state: active, accepted, removed, or stable_removed.
- Actions normalize feature names to uppercase identifiers and print corresponding `FEATURE_*` lines.
- Special handling rewrites `no_debug` to `F_NO_DEBUG` to avoid a macro collision.

## Dependencies
- Requires the generated scanner header `scan.h`.
- Uses standard C library functions and yacc-generated parsing machinery.

## Integration Points
- Compiled into `build/feature-extract` by the makefile.
- Its printed output is appended directly to the generated `rust-feature-defs.h`.

## Risks
- The grammar only handles the Rust syntax forms anticipated in the pinned upstream version.
- Edition parsing is intentionally narrow and currently only recognizes `Edition2018`.
- Output formatting is stringly-typed; malformed tokens can produce incorrect C preprocessor code.

## Test/Build Signals
- Successful parser generation/build is required for `make all`.
- Failures appear as yacc errors or malformed generated feature header content.
