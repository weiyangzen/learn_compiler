# Research: sources/gcc/gcc/config/mips/mips.h

## Purpose
This is the central MIPS target description header for GCC. It establishes the target-wide compile-time contract used by the MIPS backend: ABI identifiers, ISA taxonomy, feature predicates, driver spec fragments, register and frame layout metadata, assembler/linker defaults, and the backend-visible state structures shared with `mips.cc`.

## Important APIs/data structures
- `#define ABI_32`, `ABI_N32`, `ABI_64`, `ABI_EABI`, `ABI_O64`: numeric ABI identifiers used throughout target selection logic.
- `enum mips_isa`: canonical ISA levels from MIPS I through MIPS32/64 revisions.
- `struct mips_cpu_info`: ties a canonical CPU name to `enum processor`, ISA level, and tuning flags for use by processor selection and preprocessor builtins.
- Feature macros such as `TARGET_*`, `ISA_HAS_*`, `TUNE_*`, `ABI_*`: the file’s main API. These expose whether a given option, ABI rule, or instruction subset is active.
- Driver-spec macros such as `MIPS_ISA_LEVEL_SPEC`, `MIPS_ARCH_FLOAT_SPEC`, `MIPS_ASE_*_SPEC`, `BASE_DRIVER_SELF_SPECS`, `DRIVER_SELF_SPECS`: these normalize command-line options before cc1/as/ld phases.
- Register and ABI interfaces such as `EH_RETURN_DATA_REGNO`, `FUNCTION_PROFILER`, `CACHE_FLUSH_FUNC`, `MIPS_ICACHE_SYNC`, `CRT_CALL_STATIC_FUNCTION`, `ASM_SPEC`, `LINK_SPEC`, `SUBTARGET_*`.
- `struct mips_asm_switch`: models `.set noFOO` / `.set FOO` assembler state transitions.
- `struct mips_frame_info`: persistent description of per-function frame size, save masks, save offsets, GP save area, and frame-pointer-relative offsets.
- `struct machine_function`: MIPS-specific function state, including FCC allocation, varargs bookkeeping, frame info, GP initialization/restore tracking, interrupt mode flags, and frame-header policy flags.
- Exported globals near the end of the file, such as `mips_arch`, `mips_tune`, `mips_isa`, `mips_isa_rev`, `mips_arch_info`, `mips_tune_info`, `mips16_globals`, and `micromips_globals`.

## Control flow
The file does not implement runtime control flow directly; instead it defines the decision lattice that the MIPS backend uses elsewhere. The flow is:
1. Command-line options are normalized through spec macros like `MIPS_DEFAULT_ISA_LEVEL_SPEC`, `MIPS_ARCH_FLOAT_SPEC`, and `MIPS_ASE_*_SPEC`.
2. Those options determine ABI state, ISA revision, endianness, float mode, compression mode, and platform traits.
3. Derived predicates such as `TARGET_USE_GOT`, `TARGET_SPLIT_CALLS`, `ISA_HAS_MSA`, `ISA_HAS_SYNC`, or `TARGET_CB_ALWAYS` gate instruction selection, calling convention behavior, relocation strategy, and prologue/epilogue generation.
4. Preprocessor builtins are emitted through `TARGET_CPU_CPP_BUILTINS`, including architecture, ISA-revision, endian, ASE, and float ABI indicators.
5. Frame layout and interrupt semantics are materialized through `mips_frame_info` and `machine_function`, which backend implementation files populate and consult.

## Dependencies
- Includes `config/vxworks-dummy.h` and `config/mips/mips-opts.h`.
- Assumes GCC target infrastructure types and globals such as `enum processor`, `rtx`, `tree`, `machine_mode`, `cfun`, `flag_pic`, `epilogue_completed`, `target_flags`, `Pmode`, and many backend helper macros.
- References target/runtime hooks implemented outside the header, notably in `mips.cc`, through exported globals and macros that wrap backend functions.
- Uses platform helper macros like `VXWORKS_*`, `NETBSD_*`, and other `SUBTARGET_*` override points when overlay headers redefine them.

## Integration points
- Base contract for all MIPS overlay headers, including `mti-elf.h`, `mti-linux.h`, `netbsd.h`, `r3900.h`, `rtems.h`, `sde.h`, `sdemtk.h`, `st.h`, `vr.h`, and `vxworks.h`.
- Supplies preprocessor builtin policy through `TARGET_CPU_CPP_BUILTINS`.
- Supplies assembler and linker specs through `ASM_SPEC`, `LINK_SPEC`, `SUBTARGET_*`, and `CRT_CALL_STATIC_FUNCTION`.
- Supplies exception-handling, profiling, and trampoline/cache-flush hooks through `EH_RETURN_DATA_REGNO`, `FUNCTION_PROFILER`, `CACHE_FLUSH_FUNC`, and `MIPS_ICACHE_SYNC`.
- Supplies register allocation, ABI, and call-frame policy to the rest of the MIPS backend through the many `TARGET_*`, `ISA_HAS_*`, and frame state structures.

## Risks
- This file is macro-dense and acts as a policy hub, so small changes can silently affect many unrelated paths such as builtins, multilib selection, PIC handling, or register-save rules.
- Many predicates combine ABI, ISA, compression, and OS assumptions; incorrect edits can produce valid-looking but incompatible code generation.
- The large number of overlay override points means behavior can differ sharply by subtarget even when core macros look similar.
- Because logic is declarative and spread across macros, regressions may not surface until late phases like assembly, linking, unwinding, or ABI compatibility testing.

## Test/build signals
- The file contains explicit driver/self-spec machinery, so build signals include successful option normalization and multilib selection for combinations of `-mips*`, `-march=*`, `-mabi=*`, endianness, and ASE flags.
- Backend signals include correct preprocessor macro emission, correct assembler/linker specs, correct frame/unwind behavior, and successful generation of MIPS16/microMIPS/PIC/EH/profiling paths.
- Since the file exports key backend state structures, compile failures in `mips.cc` or other MIPS backend units are immediate indicators of incompatible API changes here.
