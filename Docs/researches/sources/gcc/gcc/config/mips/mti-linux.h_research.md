# Research: sources/gcc/gcc/config/mips/mti-linux.h

## Purpose
This header configures multilib-aware Linux behavior for `mips*-mti-linux*` targets. It defines sysroot suffix selection, startfile search prefixes, and driver self-specs that normalize ISA, ABI, FP, and Linux-specific defaults.

## Important APIs/data structures
- `MIPS_SYSVERSION_SPEC`: maps ISA selections to sysroot version tags such as `r1`, `r2`, or `r6`, with optional `-mips16` suffixing.
- `SYSROOT_SUFFIX_SPEC` and `SYSROOT_HEADERS_SUFFIX_SPEC`: derive sysroot subdirectories from micromips/endian/sysversion/float/NaN/uClibc combinations.
- `STARTFILE_PREFIX_SPEC`: chooses library search roots for `mabi=32`, `mabi=n32`, and `mabi=64`.
- `DRIVER_SELF_SPECS`: normalizes target options, then appends `BASE_DRIVER_SELF_SPECS` and `LINUX_DRIVER_SELF_SPECS`.

## Control flow
1. `MIPS_SYSVERSION_SPEC` reduces multiple ISA revisions into the multilib buckets used by the MTI Linux tree.
2. `SYSROOT_SUFFIX_SPEC` builds a concrete sysroot suffix from micromips mode, endianness, ISA bucket, float ABI, optional NaN 2008 selection, and optional uClibc.
3. `STARTFILE_PREFIX_SPEC` selects ABI-specific startup library directories.
4. `DRIVER_SELF_SPECS` injects default ISA and `-mips*`, infers float and `-msynci`, infers the ABI if omitted, may infer `-mfpxx` for ABI 32, and then applies generic MIPS plus Linux driver rules.

## Dependencies
- Depends on core MIPS driver spec fragments from `mips.h`.
- Depends on Linux-target spec helpers such as `LINUX_DRIVER_SELF_SPECS`.
- Assumes the filesystem layout of the MTI Linux sysroot and startfile directories matches the suffix logic encoded here.

## Integration points
- GCC driver integration for option rewriting and sysroot/startfile lookup.
- Toolchain filesystem integration through the exact suffix convention used by MTI Linux multilibs.
- Linux-target integration by appending the standard Linux driver rules after MIPS-specific normalization.

## Risks
- Sysroot suffix construction is stringly typed and sensitive to spec ordering; small edits can redirect the driver to the wrong libraries or headers.
- The special handling for `mips32r3/r5` and `mips64r3/r5` collapsing to `r2` is deliberate; changing it would invalidate the documented multilib matching strategy.
- ABI-specific startfile paths must stay aligned with installed runtime layouts or link failures will appear late.

## Test/build signals
- Driver traces should show the expected sysroot/header suffix for combinations of ISA, endian, float, `mnan=2008`, micromips, and `muclibc`.
- Link tests across `mabi=32`, `n32`, and `64` validate `STARTFILE_PREFIX_SPEC`.
- Multilib resolution failures or missing startup objects are the clearest regression signals.
