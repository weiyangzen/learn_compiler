# Research: sources/gcc/libffi/testsuite/libffi.go/static-chain.h

## Purpose
Defines the architecture-specific register name that libffi Go tests use as the static-chain carrier when verifying `ffi_call_go` and Go-closure behavior.

## Important APIs/Data Structures
- `STATIC_CHAIN_REG`: preprocessor macro mapped to the static-chain register for AArch64, Alpha, ARM, SPARC, x86-64, and some i386 configurations.
- `ABI_NUM` interaction on i386: the file withholds `ecx` when `ABI_NUM` indicates a nondefault calling convention.

## Control Flow
1. Evaluate the target architecture preprocessor macros in order.
2. Define `STATIC_CHAIN_REG` to the appropriate register spelling when the target is supported.
3. Leave the macro undefined on unsupported targets so higher-level tests can compile out the static-chain-specific logic.

## Dependencies
- Consumed by `aa-direct.c` and potentially other Go tests that need to reason about static-chain transport.
- Depends on compiler predefined architecture macros, not on libffi runtime APIs directly.
- Assumes register names match GCC inline assembly syntax for the target.

## Integration Points
- Acts as the configuration bridge between platform-specific ABI knowledge and generic Go static-chain tests.
- Lets one source file cover multiple architectures without hard-coding register choices inline.
- Its undefined state is part of the contract: unsupported targets should skip the real static-chain assertion path.

## Risks
- A stale or wrong register mapping makes higher-level Go tests produce false negatives or meaningless successes.
- Only a subset of architectures is enumerated, so support must be extended manually as new ports appear.
- The i386 guard acknowledges that static-chain transport may depend on the selected ABI variant.

## Test/Build Signals
- No local DejaGNU directive is present; behavior is inherited from included test logic or the surrounding build system.
