# Research: sources/gcc/gcc/config/loongarch/linux.h

## Purpose

This header defines Linux-specific GCC target configuration for the LoongArch port. Its scope is narrow: it sets default startfile search prefixes, stack-checking configuration, assembly file finalization behavior, and a capability macro for 16-byte `libatomic` ifunc usage.

Unlike the intrinsic header, this file is target-driver configuration glue. It shapes how GCC locates system libraries and which Linux runtime assumptions the backend may rely on.

## Important APIs and Data Structures

- `ABI_LIBDIR` is the central derived configuration value. It selects the library directory suffix corresponding to the default ABI when multilib and multiarch are disabled.
- ABI-dependent `ABI_LIBDIR` mappings:
  - `ABI_BASE_ILP32D` -> `"lib32"`
  - `ABI_BASE_ILP32F` -> `"lib32/f32"`
  - `ABI_BASE_ILP32S` -> `"lib32/sf"`
  - `ABI_BASE_LP64D` -> `"lib64"`
  - `ABI_BASE_LP64F` -> `"lib64/f32"`
  - `ABI_BASE_LP64S` -> `"lib64/sf"`
- Fallback:
  - if no special-case mapping applies, `ABI_LIBDIR` defaults to `"lib"`.
- Startfile search path macros:
  - `STANDARD_STARTFILE_PREFIX_1` -> `"/" ABI_LIBDIR "/"`
  - `STANDARD_STARTFILE_PREFIX_2` -> `"/usr/" ABI_LIBDIR "/"`
- Stack-checking and assembler/finalization macros:
  - `STACK_CHECK_STATIC_BUILTIN 1`
  - `STACK_CHECK_PROTECT (TARGET_64BIT ? 16 * 1024 : 12 * 1024)`
  - `TARGET_ASM_FILE_END file_end_indicate_exec_stack`
  - `STACK_CHECK_MOVING_SP 1`
- Capability macro:
  - `HAVE_IFUNC_FOR_LIBATOMIC_16B (HAVE_AS_16B_ATOMIC && OPTION_GLIBC)`

The file has no structs, enums, or functions. Its interface is entirely preprocessor-defined.

## Control Flow

This file is pure compile-time selection:

1. A top-level conditional checks three target-configuration macros:
   - `!defined(LA_DEFAULT_TARGET_MUSL)`
   - `defined(LA_DISABLE_MULTILIB)`
   - `defined(LA_DISABLE_MULTIARCH)`
2. If all three conditions hold, an `#if/#elif` chain maps `DEFAULT_ABI_BASE` to a concrete `ABI_LIBDIR` string for the configured default ABI.
3. If no branch set `ABI_LIBDIR`, a fallback `#ifndef ABI_LIBDIR` defines it as `"lib"`.
4. The chosen `ABI_LIBDIR` is used to derive two standard startfile prefixes.
5. Remaining macros set Linux-specific stack-check behavior, executable-stack note emission, and `libatomic` ifunc eligibility.

There is no runtime behavior in this file; the "control flow" is entirely macro resolution during target configuration and preprocessing.

## Dependencies

- Target configuration macros and enums expected from surrounding LoongArch GCC headers:
  - `LA_DEFAULT_TARGET_MUSL`
  - `LA_DISABLE_MULTILIB`
  - `LA_DISABLE_MULTIARCH`
  - `DEFAULT_ABI_BASE`
  - `ABI_BASE_ILP32D`
  - `ABI_BASE_ILP32F`
  - `ABI_BASE_ILP32S`
  - `ABI_BASE_LP64D`
  - `ABI_BASE_LP64F`
  - `ABI_BASE_LP64S`
  - `TARGET_64BIT`
- GCC target hooks / helper symbols:
  - `file_end_indicate_exec_stack`
- Atomic and libc capability macros:
  - `HAVE_AS_16B_ATOMIC`
  - `OPTION_GLIBC`

The file assumes those symbols are defined by the broader LoongArch/Linux GCC target machinery.

## Integration Points

- GCC driver/startfile logic consumes `STANDARD_STARTFILE_PREFIX_1` and `STANDARD_STARTFILE_PREFIX_2` when locating crt objects and libraries for Linux links.
- LoongArch ABI selection feeds directly into the `ABI_LIBDIR` mapping when multilib support has been disabled but the compiler still needs to target a multilib-style filesystem layout.
- Stack probing logic uses `STACK_CHECK_STATIC_BUILTIN`, `STACK_CHECK_PROTECT`, and `STACK_CHECK_MOVING_SP` to tailor generated stack-check code for this target.
- Assembly output finalization uses `TARGET_ASM_FILE_END` to emit executable-stack indications appropriate for Linux ELF toolchains.
- `libatomic` configuration consumes `HAVE_IFUNC_FOR_LIBATOMIC_16B` to decide whether 16-byte atomic operations can use an ifunc resolver path, explicitly tied here to glibc availability.

## Risks

- Incorrect `DEFAULT_ABI_BASE` handling would redirect GCC to the wrong library directory, causing link-time failures or ABI-mismatched runtime linkage.
- The special-case library-directory logic only activates when multilib and multiarch are both disabled and musl is not the default target. Configuration drift around those macros could unexpectedly change search paths.
- `STACK_CHECK_PROTECT` hardcodes different thresholds for 32-bit and 64-bit targets. If LoongArch Linux stack requirements change, this file can become stale without obvious compile-time failure.
- `HAVE_IFUNC_FOR_LIBATOMIC_16B` intentionally depends on glibc. Using that path with non-glibc runtimes would be unsafe; loosening the guard elsewhere would be a backend/runtime integration bug.
- The file has no local validation. Most failures show up only during toolchain configuration, linking, or target runtime testing.

## Test/Build Signals

- A successful GCC build for LoongArch Linux with `--disable-multilib` is a direct signal that the `ABI_LIBDIR` and startfile-prefix logic remains coherent for the configured ABI.
- Link tests that exercise crt object discovery and default library search paths provide the strongest validation for `STANDARD_STARTFILE_PREFIX_*`.
- Stack-check codegen tests can confirm the 32-bit vs 64-bit `STACK_CHECK_PROTECT` split and the requirement to move the stack pointer while probing.
- `libatomic` target tests on glibc-based LoongArch systems are the relevant signal for `HAVE_IFUNC_FOR_LIBATOMIC_16B`; the macro itself is only a policy gate.
- Because this file is macro-only, preprocessing and target configuration success are necessary but not sufficient. Real validation comes from link tests, codegen tests, and runtime atomic coverage on the intended libc/toolchain combination.
