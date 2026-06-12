# Research: sources/gcc/gcc/config/darwin-rust.cc

## Purpose
Defines Darwin-specific Rust front-end target metadata. The file tells gccrs that Darwin targets belong to the Unix family and currently expose themselves as Apple/macOS targets.

## Important APIs/Data Structures
- `darwin_rust_target_os_info()`: emits Rust target info key/value pairs for `target_family`, `target_os`, `target_vendor`, and `target_env`.
- `TARGET_RUST_OS_INFO` override selects that function for the Rust target hook table.
- `struct gcc_targetrustm targetrustm = TARGETRUSTM_INITIALIZER;` exports the hook table.

## Control Flow
- During Rust target initialization, the overridden OS-info hook runs and pushes four string attributes.
- The function is straight-line and data-driven; it always reports `"unix"`, `"macos"`, `"apple"`, and `""`.

## Dependencies
- Rust target hook infrastructure from `tm_rust.h`, `rust/rust-target.h`, and `rust/rust-target-def.h`.
- Assumes Darwin target selection elsewhere in GCC guarantees Mach-O/macOS semantics before this file is linked in.

## Integration Points
- Consumed by Rust conditional compilation and target-information queries in gccrs.
- Complements the broader Darwin backend without duplicating low-level ABI logic.

## Risks
- The in-file comment notes an intentional simplification: iOS/tvOS-style Darwin distinctions are not modeled yet, so all Darwin Rust targets are treated as `macos`.
- If gccrs expands platform granularity, this hook will become underspecified.

## Test/Build Signals
- No standalone tests.
- Expected signal is correct Rust target info on Darwin, especially for `cfg(target_os = "macos")`, `cfg(target_family = "unix")`, and vendor/environment queries.
