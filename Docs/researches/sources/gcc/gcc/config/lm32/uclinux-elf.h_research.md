# Research: sources/gcc/gcc/config/lm32/uclinux-elf.h

## Purpose
This header adapts the LM32 ELF target for Linux-based GNU systems, specifically a uClinux-style userspace. It overrides C++ preprocessing, library selection, startup/termination objects, linker behavior, and default PIC handling.

## Important APIs/Data Structures
- Spec macros overridden here:
  - `CPLUSPLUS_CPP_SPEC`
  - `LIB_SPEC`
  - `LIBGCC_SPEC`
  - `STARTFILE_SPEC`
  - `ENDFILE_SPEC`
  - `LINK_SPEC`
  - `LINK_GCC_C_SEQUENCE_SPEC`
  - `CC1_SPEC`
- `TARGET_OS_CPP_BUILTINS()` is mapped to `GNU_USER_TARGET_OS_CPP_BUILTINS()`.

## Control Flow
- Inclusion of this header replaces baseline ELF specs with Linux/GNU-oriented ones.
- Driver-spec flow encoded in strings:
  - `CPLUSPLUS_CPP_SPEC` forces `_GNU_SOURCE` in C++ mode.
  - `STARTFILE_SPEC` chooses `gcrt1.o` or `crt1.o` variants based on profiling flags, then adds `crti.o` and `crtbegin*.o`.
  - `ENDFILE_SPEC` adds `crtend*.o` and `crtn.o`.
  - `LINK_SPEC` selects static/shared/symbolic/export behavior and hardcodes the dynamic linker to `/lib/ld-linux.so.2`.
  - `LINK_GCC_C_SEQUENCE_SPEC` groups `libgcc`, `libatomic`, and standard libraries specially for static/static-pie links.
  - `CC1_SPEC` passes `-G*` and defaults to `-fPIC` unless `-fno-PIC` is present.

## Dependencies
- GCC generic ELF/Linux spec infrastructure, especially `GNU_USER_TARGET_OS_CPP_BUILTINS()` and `LINK_LIBATOMIC_SPEC`.
- Startup objects and runtime libraries expected to exist in the target sysroot: `crt1.o`, `crti.o`, `crtbegin.o`, `crtbeginS.o`, `crtend.o`, `crtendS.o`, `crtn.o`, `libc`, `libpthread`, `libgcc`, and optional `libatomic`.
- Baseline `elfos.h` inclusion is assumed by the comment and override pattern.

## Integration Points
- Integrates the LM32 architecture target with GNU/Linux-style driver behavior.
- Affects both compilation and linking:
  - front-end preprocessing via `_GNU_SOURCE`
  - default code generation via automatic `-fPIC`
  - final link composition via startup files and dynamic linker path
- The default dynamic linker path and PIC default must align with the deployed LM32 Linux runtime.

## Risks
- Hardcoding `/lib/ld-linux.so.2` is ABI-sensitive; if the runtime path differs, produced binaries may not start.
- Defaulting to `-fPIC` changes code-generation assumptions and may affect performance or compatibility for bare-metal-like environments.
- Startup object ordering is encoded as a long spec string; small changes can break constructor/destructor handling or profiling startup.
- The file assumes GNU libc-style behavior but labels the environment as Linux-based GNU systems; divergence in libc or runtime layout could break linking.

## Test/Build Signals
- GCC build and target-link tests would validate the presence and order of startup/end files.
- Preprocessor tests in C++ mode should observe `_GNU_SOURCE`.
- Link command-line inspection or spec tests would confirm the dynamic linker, `-fPIC` default, and grouped library sequence.
- No standalone executable code exists here; validation is via target driver behavior.
