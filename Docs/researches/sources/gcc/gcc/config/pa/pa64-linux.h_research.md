# Research: sources/gcc/gcc/config/pa/pa64-linux.h

## Purpose
This header enables 64-bit ELF Linux mode for PA-RISC and provides the Linux dynamic linker path. It also preserves a disabled draft of frame/arg-pointer elimination logic for the 64-bit Linux runtime.

## Important APIs/Data Structures
- `TARGET_ELF64 = 1`.
- `GLIBC_DYNAMIC_LINKER = "/lib64/ld64.so.1"`.
- Disabled `#if 0` block containing `ELIMINABLE_REGS` and `INITIAL_ELIMINATION_OFFSET` logic based on `pa_compute_frame_size`.

## Control Flow
- Active control flow is minimal: compile-time selection of ELF64 plus dynamic-linker name.
- The inactive block documents intended but unfinished stack-register elimination behavior for PA64 Linux.

## Dependencies
- Depends on the common PA target and Linux userland fragments.
- Uses PA helper concepts like `pa_compute_frame_size` in the disabled code path.

## Integration Points
- Selects the runtime loader path used in generated link specs.
- Forces the rest of the PA backend to take 64-bit ELF branches.

## Risks
- The commented-out elimination logic shows known incompleteness; future reactivation would need careful ABI validation.
- Incorrect loader path would break dynamic executables immediately.

## Test/Build Signals
- ELF64 Linux links should reference `/lib64/ld64.so.1`.
- Dynamic executable smoke tests are the main signal; frame-elimination behavior is currently unaffected because the related code is disabled.
