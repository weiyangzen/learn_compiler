# Research: sources/gcc/libffi/testsuite/libffi.go/aa-direct.c

## Purpose
Go-specific libffi regression that checks `ffi_call_go` can pass a static chain pointer into a trivial function and that the callee can read that pointer from the architecture-defined static-chain register.

## Important APIs/Data Structures
- `STATIC_CHAIN_REG`: architecture-specific register name supplied by `static-chain.h`.
- `doit`: trivial function that reads the register-bound `chain` variable and returns it.
- `ffi_call_go`: Go-oriented libffi entry point that accepts an explicit closure/static-chain pointer in addition to the normal CIF and call target.

## Control Flow
1. Compile the main test body only when GCC is in use and `STATIC_CHAIN_REG` is known for the target; otherwise build a no-op `main` that returns success.
2. Prepare a zero-argument pointer-return CIF using `ABI_NUM` from the Go test harness.
3. Call `doit` via `ffi_call_go`, passing `&result` as the static chain, and verify that the callee reads back that same address.

## Dependencies
- Depends on `static-chain.h` for register selection and on the Go-flavored `ffitest.h` harness for `ABI_NUM` and checks.
- Requires GCC inline assembly register variables; Clang and unsupported targets are excluded by preprocessor guards.
- Relies on libffi support for `ffi_call_go`, which is distinct from ordinary `ffi_call`.

## Integration Points
- Targets the low-level calling convention support needed by Go closures and trampolines.
- Connects libffi’s Go API to target-specific static-chain register conventions.
- Uses a minimal callee so the result isolates static-chain transport rather than general argument marshaling.

## Risks
- The source explicitly assumes trivial function prologues do not clobber the static-chain register before it is read.
- Unsupported targets fall back to a stub `main`, so lack of a real test body on some architectures is intentional.
- Any mismatch between `STATIC_CHAIN_REG` and the backend’s actual convention will make the test fail or become meaningless.

## Test/Build Signals
- Contains DejaGNU directive `dg-do run `.
- Includes: `static-chain.h`, `ffitest.h`.
