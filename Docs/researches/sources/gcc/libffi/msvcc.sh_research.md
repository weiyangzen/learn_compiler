# Research: sources/gcc/libffi/msvcc.sh

## Purpose
This shell wrapper translates GCC-style compiler and assembler flags into invocations of Microsoft's `cl`, `clang-cl`, `ml`, `ml64`, `armasm`, or `armasm64`. It lets libffi's existing build logic drive MSVC-family tools without rewriting the makefiles around native MSVC flag syntax.

## Important APIs/Data Structures
The main state variables are `args`, `linkargs`, `defines`, `includes`, `output`, `single`, `assembly`, `ml`, `cl`, `static_crt`, `debug_crt`, and `opt`. Important behaviors are the option-normalization cases for `-O*`, `-g`, `-D*`, `-I*`, `-L*`, `-m64`, `-marm`, `-marm64`, `-S`, and assembly `.S` inputs.

## Control Flow
The script loops over argv, pattern-matches each flag, and progressively rewrites GCC-style options into MSVC or assembler equivalents. After parsing, it either enters an assembly path that preprocesses `.S` into a temporary `.asm` file and runs the chosen assembler, or a C/C++ path that prefixes CRT selection flags and invokes `cl`. In both paths it optionally echoes the command in `--verbose` mode and propagates tool failure via the exit status.

## Dependencies
It depends on a Unix-like shell environment, `cygpath`, `sed`, `awk`, and Microsoft toolchain binaries. The assembly branch additionally depends on the C preprocessor stage from `cl` because libffi assembly sources use C preprocessor conditionals and includes.

## Integration Points
This wrapper is the build-time bridge for the Windows ARM and AArch64 assembly files in this task, notably `src/arm/sysv_msvc_arm32.S` and `src/aarch64/win64_armasm.S`. It also normalizes debug, optimization, and CRT-linkage flags so configure-generated builds can reuse the same high-level options across GCC-like and MSVC-like toolchains.

## Risks
The translation logic is heuristic and incomplete by design, so unfamiliar GCC flags may be silently dropped or passed through incorrectly. The assembly pipeline is especially sensitive because it rewrites outputs, injects `_M_ARM` or `_M_ARM64`, and depends on preprocessed assembly formatting remaining acceptable to the Microsoft assemblers.

## Test/Build Signals
Good signals are successful compilation of both C and `.S` inputs through the wrapper, especially ARM32 and ARM64 assembly sources. The `awk` filtering around `cl` is also meant to surface invalid command-line flags as errors, so mis-mapped options should show up at build time rather than being silently ignored.
