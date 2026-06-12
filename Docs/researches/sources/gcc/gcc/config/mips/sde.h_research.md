# Research: sources/gcc/gcc/config/mips/sde.h

## Purpose
This header configures the MIPS SDE target variant. It specializes driver self-specs, assembler and linker behavior, exception-return register choices, ABI-visible C type names, and the way GCC emits static init/fini calls in mixed MIPS16 environments.

## Important APIs/data structures
- `DRIVER_SELF_SPECS`: normalizes ISA, `-mips*`, float settings, ABI choice, removes redundant `-mfp64` for `mabi=n32`, forces an endian option, then appends base MIPS driver rules.
- `SUBTARGET_ASM_SPEC`: adds `--trap` for non-MIPS I and forces `-no-mips16` when `-mips16` is selected so handwritten assembler stays opt-in.
- `LINK_SPEC`: maps ABI/endian combinations to specific ELF emulations.
- `DEFAULT_SIGNED_CHAR 0`: defaults `char` to unsigned.
- `EH_RETURN_DATA_REGNO(N)`: uses registers `$7` and `$6` for up to two EH data words.
- `MIPS_EPILOGUE_TEMP_REGNUM`: uses `K0` for interrupt handlers, otherwise `$5`.
- `SIZE_TYPE`, `PTRDIFF_TYPE`: force `long`-based definitions.
- `CRT_CALL_STATIC_FUNCTION`: emits `.set nomips16` wrapped `jal` calls for `.init`/`.fini`.

## Control flow
1. Driver specs normalize ISA, float, ABI, and endianness before invoking later phases.
2. Assembler spec forces trap behavior and suppresses implicit MIPS16 assembly mode.
3. Link spec selects ABI-specific ELF emulation names.
4. EH and epilogue macros steer unwind/return plumbing for generated code.
5. `CRT_CALL_STATIC_FUNCTION` forces startup/shutdown calls into consistent 32-bit non-MIPS16 form even in mixed-mode builds.

## Dependencies
- Depends on core MIPS driver spec macros and backend state such as `cfun->machine->interrupt_handler_p`.
- Assumes specific linker emulation names exist for the SDE environment.
- Relies on GCC startup/CRT hooks consulting `CRT_CALL_STATIC_FUNCTION`.

## Integration points
- Driver, assembler, and linker integration through `DRIVER_SELF_SPECS`, `SUBTARGET_ASM_SPEC`, and `LINK_SPEC`.
- EH/unwind integration through `EH_RETURN_DATA_REGNO`.
- Prologue/epilogue integration through `MIPS_EPILOGUE_TEMP_REGNUM`.
- Runtime/startup integration through `CRT_CALL_STATIC_FUNCTION`.

## Risks
- The `-no-mips16` enforcement exists for compatibility with external assembly; removing it could break build systems that assume non-MIPS16 assembly by default.
- Type overrides for `size_t`/`ptrdiff_t` and unsigned `char` are ABI-visible.
- The mixed-mode `.init`/`.fini` handling is subtle; incorrect edits could produce startup objects that disagree on instruction-set mode.

## Test/build signals
- Driver output should show normalized ABI/endian/ISA options and stripped redundant `-mfp64` for `mabi=n32`.
- Startup objects and mixed MIPS16 builds should emit `.set nomips16` around CRT static calls.
- EH and interrupt-handler codegen are useful regression points for register and epilogue-temp changes.
