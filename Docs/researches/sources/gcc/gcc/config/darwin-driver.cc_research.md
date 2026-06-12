# Research: sources/gcc/gcc/config/darwin-driver.cc

## Purpose
Extends the GCC driver for native Darwin hosts. The file normalizes deployment target versions, derives defaults from the running system or environment, converts `-arch` flags into multilib-relevant `-m32`/`-m64` options, optionally injects a sysroot from `SDKROOT`, and adds Darwin-specific linker defaults.

## Important APIs/Data Structures
- `validate_macosx_version_min(const char *)`: validates and may rewrite deployment target strings.
- Native-only helper `darwin_find_version_from_kernel()`: converts `kern.osrelease` to a macOS deployment target.
- `darwin_default_min_version()`: resolves the default minimum deployment target from `MACOSX_DEPLOYMENT_TARGET`, kernel version, or `DEF_MIN_OSX_VERSION`.
- `maybe_get_sysroot_from_sdkroot()`: validates `SDKROOT` for use as `-sysroot`.
- `darwin_driver_init(unsigned int *, struct cl_decoded_option **)`: main driver rewrite pass over decoded options.

## Control Flow
- `darwin_driver_init` scans the decoded option vector once, removing and recording `-arch` and `-mmacosx-version-min` arguments, detecting explicit sysroot requests, and rewriting legacy `-ObjC`/`-ObjC++` forms into `-x objective-c` / `objective-c++`.
- After the scan, it derives conflicts and default architecture behavior, then appends synthesized `-m32` or `-m64` options if needed.
- If the user did not pass a sysroot, it consults `SDKROOT` and appends `-sysroot` when the environment variable is a readable absolute path other than `/`.
- If the deployment target was not explicit, it computes one, validates it, and appends both `-mmacosx-version-min` and an assembler-facing `-asm_macosx_version_min`.
- If the user did not request exported-symbol behavior through linker flags, it appends `-nodefaultexport`.

## Dependencies
- GCC driver option machinery: `cl_decoded_option`, `generate_option`, `OPT_*` enumerators, `memmove`, and diagnostic helpers.
- Native Darwin path/version helpers use `sysctl`, `KERN_OSRELEASE`, and environment variables.
- Compile-time feature macros such as `DARWIN_X86`, `DARWIN_PPC`, and `CROSS_DIRECTORY_STRUCTURE` shape the behavior.

## Integration Points
- Runs from `GCC_DRIVER_HOST_INITIALIZATION` in `darwin.h`, before subcommands are built.
- Coordinates with linker and assembler specs in `darwin.h` by ensuring canonical deployment-target options are always present.
- The validated deployment target directly affects later Darwin back-end decisions in `darwin.cc`.

## Risks
- Behavior is highly policy driven: Apple compatibility decisions such as how Darwin major versions map to macOS versions are encoded directly and must be maintained as platforms evolve.
- The code mutates the option array in place; off-by-one mistakes would be serious, although the memmove patterns are standard GCC driver code.
- Environment-derived defaults (`MACOSX_DEPLOYMENT_TARGET`, `SDKROOT`) can change output without explicit command-line flags.

## Test/Build Signals
- No unit tests live here.
- The main signals are correct option rewriting for Darwin driver invocations, sensible warnings on conflicting `-arch`/`-m32`/`-m64` combinations, and correct defaulting of deployment target and sysroot in native builds.
