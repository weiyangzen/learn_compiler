# Research: sources/gcc/gcc/config/arc/linux.h

## Purpose
`linux.h` adapts the ARC backend to GNU/Linux targets. It selects Linux-specific linking, startup, profiling, thread-pointer, exception, and cache-flush behavior, and it changes several ABI and code-generation defaults relative to bare-metal ELF.

## Important APIs/data structures
- Overrides `DWARF2_UNWIND_INFO`, `LINK_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`, `LIB_SPEC`, `TARGET_ASM_FILE_END`, `TARGET_SDATA_DEFAULT`, `TARGET_MMEDIUM_CALLS_DEFAULT`, `TARGET_ARC_TP_REGNO_DEFAULT`, `TARGET_INDEXED_LOADS_DEFAULT`, `TARGET_AUTO_MODIFY_REG_DEFAULT`, `ATTRIBUTE_PCS`, and `TARGET_CODE_DENSITY_FRAME_DEFAULT`.
- Defines dynamic linker paths through `GLIBC_DYNAMIC_LINKER` and `UCLIBC_DYNAMIC_LINKER`.
- Provides a Linux-specific `CLEAR_INSN_CACHE(beg, end)` macro that issues a `trap_s 0` system call using fixed registers `r0`, `r1`, `r2`, and `r8`.
- Provides a Linux-specific `PROFILE_HOOK` that calls `_mcount` and passes the initial return address register value.

## Control flow
- Driver specs choose dynamic vs static linking, endianness, Linux emulation names, and dynamic linker paths from `LINK_SPEC`.
- Startup and endfile selection flow through `LINUX_OR_ANDROID_LD`, allowing Android-specific variants when applicable.
- Instruction-cache invalidation for generated code is done inline by the `CLEAR_INSN_CACHE` macro using the Linux syscall ABI.
- Profiling inserts a call to `_mcount` with the return address as an argument.

## Dependencies
- Depends on generic GCC Linux macros such as `GNU_USER_TARGET_OS_CPP_BUILTINS`, `GNU_USER_DYNAMIC_LINKER`, `GNU_USER_TARGET_STARTFILE_SPEC`, and `LINUX_OR_ANDROID_LD`.
- Uses GCC RTL helpers `get_hard_reg_initial_val`, `gen_rtx_SYMBOL_REF`, and `emit_library_call` inside `PROFILE_HOOK`.
- Assumes Linux ARC syscall numbering and ABI conventions, especially thread pointer in `r25` and `SYS_cacheflush` as syscall 244.

## Integration points
- This header is the Linux subtarget layer paired with `arc.h`.
- It aligns GCC code generation with the Linux ARC ABI, including medium calls by default, no SDATA by default, and disabled indexed/auto-modify loads unless explicitly enabled.
- `TARGET_ASM_FILE_END` is redirected to `file_end_indicate_exec_stack`, tying ARC Linux output into executable-stack note handling.

## Risks
- The file has duplicated `SUBTARGET_CPP_SPEC` definitions; they are identical here, but duplication is maintenance risk.
- Inline syscall encoding in `CLEAR_INSN_CACHE` is ABI-sensitive and would break if register or syscall conventions changed.
- Linker spec behavior is complex and target-libc dependent, so misconfiguration can surface only at link time.

## Test/build signals
- Strong signals include successful glibc/uClibc Linux linking, correct dynamic linker selection, correct pthread macro injection, and functioning profiling builds.
- JIT-like or trampoline tests should exercise `CLEAR_INSN_CACHE`, since this file is where Linux ARC cache synchronization is defined.
