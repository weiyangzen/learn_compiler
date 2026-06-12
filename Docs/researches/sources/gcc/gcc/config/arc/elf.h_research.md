# Research: sources/gcc/gcc/config/arc/elf.h

## Purpose
`elf.h` specializes the ARC backend for bare-metal ELF targets. It sets linker/startup defaults, exception and profiling behavior, ABI defaults such as small-data and medium-call policy, and several target defaults that differ from Linux.

## Important APIs/data structures
- Overrides target macros including `DWARF2_UNWIND_INFO`, `LINK_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`, `LIB_SPEC`, `TARGET_SDATA_DEFAULT`, `TARGET_MMEDIUM_CALLS_DEFAULT`, `TARGET_ARC_TP_REGNO_DEFAULT`, `TARGET_INDEXED_LOADS_DEFAULT`, `TARGET_AUTO_MODIFY_REG_DEFAULT`, `ATTRIBUTE_PCS`, and `TARGET_CODE_DENSITY_FRAME_DEFAULT`.
- Adds `ARC_TLS_EXTRA_START_SPEC` and exposes it through `SUBTARGET_EXTRA_SPECS`.
- Defines `TARGET_ASM_FILE_END` as `arc_file_end`.
- Overrides `LINK_GCC_C_SEQUENCE_SPEC` to default to `-lc -lnosys` when no explicit specs file or `-nolibc` is used.
- Provides a `PROFILE_HOOK` implementation that emits a call to `__mcount` via RTL.

## Control flow
- GCC's driver and spec expansion choose the ELF linker and startup sequences from the overridden `*_SPEC` macros.
- Bare-metal profiling inserts a library call to `__mcount` at function entry through the `PROFILE_HOOK` macro.
- ARC backend assembly finalization calls `arc_file_end` because `TARGET_ASM_FILE_END` is redirected here.

## Dependencies
- Depends on generic GCC ELF/startfile infrastructure and on ARC backend support for `arc_file_end`.
- Uses GCC RTL builders such as `gen_rtx_SYMBOL_REF` and `emit_library_call`.
- Optionally consumes `ARC_MULTILIB_CPU_DEFAULT` to define `MULTILIB_DEFAULTS`.

## Integration points
- This header is the ELF bare-metal companion to `arc.h`; it reconfigures startup objects, linker choices, and ABI defaults without changing the core ARC machine model.
- Works with multilib selection through `MULTILIB_DEFAULTS` and with TLS startup through `crttls.o`.
- The no-thread-pointer default (`TARGET_ARC_TP_REGNO_DEFAULT -1`) distinguishes bare-metal ARC from Linux ARC.

## Risks
- Startup and link specs are fragile because they must match the runtime layout supplied by the toolchain.
- Defaulting to `-lc -lnosys` is convenient for bare-metal but can hide configuration issues if a more specialized specs file was expected.
- Profiling behavior differs materially from Linux because the hook calls `__mcount` with no extra return-address argument.

## Test/build signals
- Validation signals include successful bare-metal linking, correct startup object ordering, and profiling builds that resolve `__mcount`.
- Multilib and TLS configurations should be tested because this file injects both default multilib CPU selection and TLS startup objects.
