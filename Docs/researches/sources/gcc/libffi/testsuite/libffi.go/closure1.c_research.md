# Research: sources/gcc/libffi/testsuite/libffi.go/closure1.c

## Purpose
Go-closure regression that checks `ffi_prep_go_closure` and `ffi_call_go` can cooperate so a closure callback receives its closure object pointer as the returned value.

## Important APIs/Data Structures
- `doit`: Go-closure callback that ignores the CIF and arguments and writes the `closure` pointer into `rvalue`.
- `ffi_go_closure`: libffi closure object used by the Go API instead of the generic executable closure allocator.
- `ffi_prep_go_closure` and `ffi_call_go`: Go-specific setup and call APIs under test.

## Control Flow
1. Prepare a zero-argument pointer-return CIF using the Go harness ABI constant.
2. Initialize an `ffi_go_closure` with `ffi_prep_go_closure` so that `doit` becomes callable through libffi-generated glue.
3. Invoke the closure entry point with `ffi_call_go`, passing `&cl` as the closure/static-chain pointer, and verify the callback returns that same address.

## Dependencies
- Depends on the Go-local `ffitest.h` harness for `ABI_NUM` and assertions.
- Uses libffi’s Go closure API rather than ordinary `ffi_closure_alloc`/`ffi_prep_closure_loc`.
- Assumes the generated closure entry point can be reinterpreted as `void *(*)(void)` for this zero-argument test.

## Integration Points
- Provides direct coverage for the Go-specific closure path, which is separate from generic C closure support.
- Models the common runtime need to recover closure context from an indirect call.
- Complements `aa-direct.c` by testing the full closure object path, not just direct static-chain transport.

## Risks
- If the Go closure ABI diverges from the generic ABI on a target, this file is one of the first places it will show up.
- The callback body is intentionally simple, so failures usually indicate setup or context propagation issues.
- The test does not cover argument decoding because its goal is closure-context transport.

## Test/Build Signals
- Contains DejaGNU directive `dg-do run `.
- Includes: `ffitest.h`.
