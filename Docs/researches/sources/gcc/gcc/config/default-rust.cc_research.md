# Research: sources/gcc/gcc/config/default-rust.cc

## Purpose
Instantiates the default Rust front-end target hook table for targets without Rust-specific customization.

## Important APIs/Data Structures
- `struct gcc_targetrustm targetrustm = TARGETRUSTM_INITIALIZER;`.
- The file comment states the intended layering rule: any target-specific Rust hook definitions should be exposed through `tm_rust.h`.

## Control Flow
No runtime flow exists. The translation unit just defines the default Rust hook table object.

## Dependencies
- `tm_rust.h`, `rust/rust-target.h`, and `rust/rust-target-def.h`.
- Core configuration headers.

## Integration Points
- Used as the fallback Rust target implementation when OS-specific files such as `darwin-rust.cc` or `dragonfly-rust.cc` are not linked instead.

## Risks
- Generic by design; any missing target customization falls back silently.
- Like the other default hook objects, it must stay free of target-specific assumptions.

## Test/Build Signals
- Successful build and link provide the main signal.
- Behavioral correctness is checked indirectly through Rust target-info queries on platforms using the default hooks.
