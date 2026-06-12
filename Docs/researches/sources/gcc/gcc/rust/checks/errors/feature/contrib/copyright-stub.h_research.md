# Research: sources/gcc/gcc/rust/checks/errors/feature/contrib/copyright-stub.h

## Purpose
This stub supplies the fixed prologue for the generated `rust-feature-defs.h` file, including the copyright header, GPL notice, and the include of `rust-feature-defs-rfl.h`.

## Important APIs/Data Structures
- Contains only static text plus a `YYYY` placeholder for the generation year.
- Ends with `#include "rust-feature-defs-rfl.h"` so the generated header always prepends local Rust-for-Linux feature additions.

## Control Flow
- The makefile pipes this stub through `sed` to replace `YYYY`.
- The generated macro list is appended after this stub.

## Dependencies
- Consumed by the makefile generation pipeline.

## Integration Points
- Ensures generated feature definitions always include repository-local supplemental feature entries before the upstream-derived list.

## Risks
- If the stub drifts from the expectations in `rust-feature-defs.h`, generated headers may lose required includes or legal boilerplate.

## Test/Build Signals
- The signal is the shape of the generated header; there is no independent test logic here.
