# Research: sources/gcc/gcc/config/microblaze/microblaze.h

## Purpose
This is the primary target-configuration header for GCC's MicroBlaze backend. It establishes default target flags, ABI register assignments, assembler/linker specs, DWARF and exception-handling conventions, and core data-layout rules used by the backend and driver.

## Important APIs/Data Structures
- `enum pipeline_type` selects between `MICROBLAZE_PIPE_3` and `MICROBLAZE_PIPE_5` for scheduling-related behavior.
- External state imported from `microblaze.cc` includes `microblaze_print_operand_punct`, `microblaze_section_threshold`, `microblaze_debugger_regno`, `microblaze_no_unsafe_delay`, `microblaze_has_clz`, and `microblaze_pipe`.
- Driver/spec macros include `DRIVER_SELF_SPECS`, `ASM_SPEC`, `LINK_SPEC`, `CC1_SPEC`, and `EXTRA_SPECS`.
- ABI constants such as `MB_ABI_STACK_POINTER_REGNUM`, `MB_ABI_SUB_RETURN_ADDR_REGNUM`, `MB_ABI_FIRST_ARG_REGNUM`, and related register-number macros define call/return and frame conventions.
- Debug/unwind macros include `DEBUGGER_REGNO`, `DWARF_FRAME_RETURN_COLUMN`, `INCOMING_RETURN_ADDR_RTX`, `RETURN_ADDR_OFFSET`, and `EH_RETURN_*`.
- Layout macros define endianness, scalar sizes, alignment, and language-visible types such as `SIZE_TYPE` and `PTRDIFF_TYPE`.

## Control Flow
The file is declarative rather than procedural. GCC's driver, front end, and backend consult the macros here while parsing options, invoking the assembler/linker, laying out objects, and emitting unwind/debug metadata. Option normalization in `DRIVER_SELF_SPECS` removes conflicting switches before later specs run, while later code-generation phases consume the ABI and layout macros directly.

## Dependencies
- Depends on MicroBlaze backend implementation in `microblaze.cc` for exported globals and helper entry points like `microblaze_cpp_define`.
- Relies on GCC-wide target machinery for spec expansion, RTL builders such as `gen_rtx_REG`, DWARF constants, and tree/RTL macros.
- Assumes ELF object format and Xilinx linker-script conventions through `OBJECT_FORMAT_ELF` and the default `xilinx.ld%s` script reference.

## Integration Points
- Preprocessor integration happens through `TARGET_CPU_CPP_BUILTINS()`.
- Driver integration happens through `DRIVER_SELF_SPECS`, `CC1_SPEC`, and `EXTRA_SPECS`.
- Assembler and linker invocation are shaped by `ASM_SPEC` and `LINK_SPEC`.
- Debugger and unwinder integration is controlled by the debugger-register map and DWARF/EH macros.
- ABI integration reaches the prologue/epilogue and argument-passing code through the register-number constants.

## Risks
- The return-address comments explicitly note a knowingly inaccurate incoming-RA model kept for GDB compatibility; changing it requires coordinated debugger changes.
- Spec strings are dense and order-sensitive, so conflicting option rewrites or linker defaults are easy to break silently.
- Layout and alignment macros are fundamental ABI surface; incorrect edits would cause broad codegen or interoperability regressions.
- Several feature checks are indirect, such as `TARGET_HAS_CLZ`, and depend on runtime/backend globals matching option parsing.

## Test/Build Signals
Build health is mostly indirect: this header must preprocess cleanly and produce coherent driver/backend behavior when the MicroBlaze target is configured. Useful signals are successful target builds, option/spec tests, ABI-sensitive code-generation tests, and debug/unwind validation for return-address handling.
