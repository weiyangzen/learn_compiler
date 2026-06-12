# Research: sources/gcc/gcc/config/rs6000/rtems.h

**Purpose**

`rtems.h` customizes the generic RS/6000 target for RTEMS on ELF. It overrides preprocessor builtins, ABI defaults, assembler and linker specs, startup file selection, and several 32-bit versus 64-bit policy decisions to make the PowerPC backend generate RTEMS-compatible binaries.

**Important APIs/Data Structures**

- `TARGET_OS_CPP_BUILTINS()` emits RTEMS-specific predefined macros such as `__rtems__`, `__USE_INIT_FINI__`, and CPU/endian assertions based on `TARGET_64BIT`.
- `SUBSUBTARGET_OVERRIDE_OPTIONS` is the main option-sanitizing macro. It inspects `rs6000_isa_flags` and adjusts ABI mode, code model, and disallowed flags when `-m64` is selected.
- `OS_MISSING_POWERPC64`, `TARGET_AIX`, `DOT_SYMBOLS`, `TARGET_CMODEL`, and `SET_CMODEL` redefine generic RS/6000 assumptions for this OS.
- `ASM_SPEC`, `ASM_SPEC32`, `ASM_SPEC64`, `ASM_SPEC_COMMON`, `LINK_OS_DEFAULT_SPEC`, `LINK_OS_SPEC32`, and `LINK_OS_SPEC64` drive assembler and linker invocation.
- `RTEMS_STARTFILE_SPEC` and `RTEMS_ENDFILE_SPEC` select the RTEMS-specific CRT object sequence.
- `LINK_GCC_C_SEQUENCE_SPEC` chooses between board-specific link sequencing and the normal GNU-user sequence.

**Control Flow**

- If `IN_LIBGCC2` is set, the header derives `TARGET_64BIT` directly from compiler predefines so libgcc sees a compile-time constant rather than option machinery.
- `TARGET_OS_CPP_BUILTINS()` branches on `TARGET_64BIT`: 64-bit builds define `__PPC64__`-style macros, while 32-bit builds emit standard PowerPC macros and invoke `TARGET_OS_SYSV_CPP_BUILTINS()`.
- `SUBSUBTARGET_OVERRIDE_OPTIONS` runs after option decoding. When `OPTION_MASK_64BIT` is present, it forces ELFv2 ABI state, rejects incompatible flags like `-mrelocatable`, `-meabi`, and `-mprototype`, verifies `-mpowerpc64`, and normalizes the code model.
- Assembler and linker command construction split first on `-m64`, then use `ENDIAN_SELECT(...)` to choose the correct emulation name for big- or little-endian ELF.
- Function-size emission and TOC section selection are also conditional on `TARGET_64BIT` and `flag_pic`, affecting assembly output rather than C-visible semantics.

**Dependencies**

- Reuses many macros and conventions from `linux64.h`, `freebsd64.h`, and GNU user-target infrastructure, as the comments note directly.
- Depends on RS/6000 backend globals and enums such as `rs6000_isa_flags`, `rs6000_current_cmodel`, `rs6000_elf_abi`, `rs6000_current_abi`, `ABI_ELFv2`, and `OPTION_MASK_*`.
- Uses GCC helper APIs like `builtin_define`, `builtin_define_std`, `builtin_assert`, `error`, `assemble_name`, and `rs6000_output_function_entry`.
- Relies on linker/assembler spec helpers such as `ENDIAN_SELECT`, `FPIE_OR_FPIC_SPEC`, and `GNU_USER_TARGET_LINK_GCC_C_SEQUENCE_SPEC`.

**Integration Points**

- Included as the RTEMS-specific subtarget layer on top of the generic RS/6000 backend.
- Affects all compilation stages: front-end predefined macros, cc1 option normalization, assembler flags, linker emulation choice, CRT object selection, and exception-handling data encoding.
- Aligns RTEMS with Linux/FreeBSD-derived PowerPC64 conventions in places where the generic RS/6000 defaults are not sufficient.

**Risks**

- The file explicitly contains extensive copy-and-paste from `linux64.h` and `freebsd64.h`; maintenance drift is the main structural risk.
- 32-bit RTEMS is documented as unable to save and restore 64-bit registers, so incorrect multilib or flag selection can create ABI-invalid code.
- `SUBSUBTARGET_OVERRIDE_OPTIONS` mutates option state while also emitting errors; this is easy to regress if new option bits or code models are added upstream.
- Redefining `TARGET_AIX` and disabling `DOT_SYMBOLS` changes assumptions inherited from the base target, so omissions elsewhere may show up as subtle symbol or ABI mismatches.

**Test/Build Signals**

- The header is exercised whenever GCC is built or tested for PowerPC RTEMS multilibs, especially 32/64-bit matrix coverage and endian-specific linker invocations.
- Its safety depends on option-combination tests: `-m64` with incompatible `-mrelocatable`, `-meabi`, `-mprototype`, or TOC/code-model options should trigger the documented diagnostics.
- There are no standalone functions to unit test here; the relevant signals are successful target configuration, correct predefined macros, correct assembler/linker commands, and passing RTEMS runtime/startfile link sequences.
