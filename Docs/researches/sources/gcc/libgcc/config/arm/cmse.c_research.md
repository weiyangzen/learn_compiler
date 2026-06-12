# Research: sources/gcc/libgcc/config/arm/cmse.c

## Purpose
Implements `cmse_check_address_range`, the ARMv8-M Security Extensions helper that validates whether an address range is accessible under requested security and privilege constraints.

## Important APIs/Data Structures
Exports `cmse_check_address_range(void *p, size_t size, int flags)` under `__ARM_FEATURE_CMSE & 1`. It uses `cmse_address_info_t`, TT-family intrinsics (`cmse_TT`, `cmse_TTT`, `cmse_TTA`, `cmse_TTAT`), and flag constants such as `CMSE_MPU_UNPRIV`, `CMSE_MPU_READWRITE`, `CMSE_MPU_READ`, `CMSE_AU_NONSECURE`, and `CMSE_MPU_NONSECURE`.

## Control Flow
The function first rejects wrapped ranges and unknown flags, then chooses the appropriate TT instruction variant based on requested privilege/security level. It compares the permission records for the range start and end to ensure the range does not cross MPU/SAU/IDAU boundaries, then checks the requested read/readwrite/nonsecure permissions and either returns the original pointer or `NULL`.

## Dependencies
Depends on `<arm_cmse.h>` and on compiler support for ARMv8-M CMSE intrinsics and feature macros. Behavior differs when `__ARM_FEATURE_CMSE & 2` enables non-secure address-space support.

## Integration Points
This helper underpins CMSE-aware code generation and runtime permission checks for secure gateway and memory validation logic on ARMv8-M. It is only present when the toolchain is built for CMSE-capable targets.

## Risks
Security correctness depends on exact interpretation of flags and on rejecting range wraparound and boundary-crossing cases. Feature-conditional code paths for non-secure checks can diverge if not tested on both CMSE level variants.

## Test/Build Signals
The compile-time feature guard is the main build signal. Runtime tests should cover wrapped ranges, invalid flags, single-region and boundary-crossing ranges, privileged versus unprivileged checks, and secure versus non-secure permission combinations.
