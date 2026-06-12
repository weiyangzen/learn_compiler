# Research: sources/gcc/gcc/config/bfin/elf.h

## Purpose
This subtarget header specializes the generic Blackfin target for bare-metal ELF environments. It overrides startup/end files, default libraries, label prefixing, FDPIC-specific CRT helper emission, and driver self-spec rewrites.

## Important APIs/Data Structures
- `STARTFILE_SPEC`, `ENDFILE_SPEC`, and `LIB_SPEC` define the crt objects, libraries, and linker scripts selected for simulator, SDRAM, multicore, and CPU-specific builds.
- `USER_LABEL_PREFIX "_"` changes symbol emission conventions for this environment.
- `CRT_CALL_STATIC_FUNCTION(SECTION_OP, FUNC)` emits a Blackfin FDPIC-specific sequence for calling static constructors/destructors when `__BFIN_FDPIC__` is defined.
- `SUBTARGET_DRIVER_SELF_SPECS` rewrites `-mfdpic` and `-mid-shared-library` into simulator mode.

## Control Flow
- The GCC driver consumes these spec strings while building linker and startup-file command lines.
- If FDPIC CRT helper generation is enabled, crt code expansion uses `CRT_CALL_STATIC_FUNCTION` to emit a register-based call sequence around section switches.
- CPU and memory options flow through `LIB_SPEC` to choose the appropriate linker script or to error when no processor type is supplied.

## Dependencies
- Depends on generic Blackfin macros from `bfin.h`, including `TEXT_SECTION_ASM_OP` and the surrounding driver-spec framework.
- Assumes CPU option names such as `bf512`, `bf561`, and `bf592` exist and match the backend option parser.
- Relies on startup objects and linker scripts like `basiccrt561b`, `bf561m.ld`, and `bfin-common-sc.ld` being provided by the toolchain runtime.

## Integration Points
- Included as an environment-specific override layered on top of the base Blackfin backend configuration.
- Interacts directly with GCC driver spec evaluation and the linker script layout of the Blackfin ELF runtime.
- The FDPIC helper macro integrates with CRT startup/teardown code rather than regular user function codegen.

## Risks
- The large `LIB_SPEC` matrix is brittle; missing a CPU case or linker script name breaks linking late.
- The environment assumes specific runtime object names and simulator library availability, so packaging mismatches surface as link-time failures.
- Symbol-prefix and CRT-call changes are ABI-visible and can break interoperability with prebuilt runtime objects.

## Test/Build Signals
- Link tests should cover simulator and non-simulator builds, SDRAM variants, BF561 multicore combinations, and missing-CPU diagnostics.
- Bare-metal startup tests would confirm correct startup object ordering and underscore-prefixed symbol expectations.
- FDPIC-enabled runtime tests should verify the generated static function call stub sequence in crt code.
