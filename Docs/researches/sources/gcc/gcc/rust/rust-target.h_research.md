# Research: sources/gcc/gcc/rust/rust-target.h

## Purpose
Declares the Rust frontend's target-hook struct type and the external target-hook instance used to collect target-specific Rust configuration data.

## Important APIs/data structures
- Macro adapters:
  - `DEFHOOKPOD`
  - `DEFHOOK`
  - `DEFHOOK_UNDOC`
  - `HOOKSTRUCT`
- Inclusion of `rust-target.def` under those macros, generating `struct gcc_targetrustm`.
- External declarations:
  - `extern void rust_add_target_info(const char *, const char *);`
  - `extern struct gcc_targetrustm targetrustm;`

## Control flow
This header is declarative. Its main effect is macro expansion: including `rust-target.def` with these definitions creates the target-hook struct layout that callers use at runtime.

## Dependencies
- Depends on `rust-target.def` and GCC target-hook macro conventions.

## Integration points
- `rust-lang.cc` implements `rust_add_target_info`.
- `rust-session-manager.cc` calls `targetrustm.rust_cpu_info()` and `targetrustm.rust_os_info()`.
- Actual target backends provide/populate `targetrustm`.

## Risks
- Macro-generated struct definitions are sensitive to GCC hook conventions and to the contents of `rust-target.def`.
- There is no namespace isolation; symbols are GCC-global by design.

## Test/build signals
- Build/link errors would surface if target backends fail to provide `targetrustm`.
- Runtime target-option dumps provide a practical integration signal that these hooks executed.
