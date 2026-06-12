# Research: sources/gcc/gcc/config/freebsd-rust.cc

## Purpose
Implements the FreeBSD-specific Rust frontend OS information hook so Rust target metadata matches the underlying GCC target.

## Important APIs/Data Structures
- `freebsd_rust_target_os_info()` registers:
  - `target_family = "unix"`
  - `target_os = "freebsd"`
  - `target_vendor = "unknown"`
  - `target_env = ""`
- Exported through `TARGET_RUST_OS_INFO` and `targetrustm`.

## Control Flow
1. Rust frontend target initialization installs `targetrustm`.
2. The frontend calls the OS info hook to populate Rust target configuration metadata.

## Dependencies
- Uses Rust frontend APIs from `rust/rust-target.h` and `rust/rust-target-def.h`.
- Depends on GCC's Rust frontend being enabled.

## Integration Points
- Only affects GCC Rust frontend behavior for FreeBSD targets.
- Provides the values used by Rust conditional compilation and target-introspection logic.

## Risks
- Small surface, but frontend-visible strings must match Rust ecosystem expectations.
- Any divergence from the canonical target triple vocabulary can break conditional compilation in user crates.

## Test/Build Signals
- Relevant checks are Rust frontend build success and compile tests that inspect `cfg(target_os = "freebsd")`, `target_family`, and related target metadata.
