# Research: sources/cmake/Modules/UseEcos.cmake

## Purpose
Provides legacy eCos build integration by validating the eCos toolchain environment, selecting cross-compilers, generating the eCos tree, and wrapping application executables with eCos-specific compile/link/post-build behavior.

## Important APIs/Data Structures
- Tool-discovery state: `ECOSCONFIG_EXECUTABLE`, `Tclsh_FOUND`, `$ENV{ECOS_REPOSITORY}`.
- Public macros:
  `ECOS_ADD_INCLUDE_DIRECTORIES`,
  `ECOS_USE_ARM_ELF_TOOLS`,
  `ECOS_USE_PPC_EABI_TOOLS`,
  `ECOS_USE_I386_ELF_TOOLS`,
  `ECOS_ADJUST_DIRECTORY`,
  `ECOS_ADD_EXECUTABLE`.
- Internal macro `ECOS_ADD_TARGET_LIB` establishes generated `ecos/makefile` and `ecos/install/lib/target.ld`.
- Build parameters: `ECOS_LD_MCPU`, `ECOS_ARCH_PREFIX`, `ECOS_CONFIG_FILE`, `ECOS_DEFINITIONS`.

## Control Flow
- Configure time starts by finding `ecosconfig`, validating `ECOS_REPOSITORY/ecos.db`, and finding `tclsh`.
- Toolchain-selection macros mutate core compiler variables and set architecture-specific helper prefixes.
- `ECOS_ADD_INCLUDE_DIRECTORIES` adds either the parent source directory or current directory plus the generated eCos include directory.
- `ECOS_ADJUST_DIRECTORY` rewrites relative source paths one level upward, matching the common `ProjectSources.txt` layout.
- `ECOS_ADD_TARGET_LIB` ensures an `ecos/` build directory exists, makes user sources depend on generated `target.ld`, generates `ecos/makefile` via `ecosconfig tree`, then runs `make -C ecos`.
- `ECOS_ADD_EXECUTABLE` injects eCos compile definitions, rewrites generic C/C++ compile and link rules for the cross toolchain, emits `.elf`, `.bin`, `.srec`, and `.lst` artifacts, and creates `ecosclean`, `normalclean`, and `listing` helper targets.

## Dependencies
- External programs: `ecosconfig`, `tclsh`, shell `sh`, `make`, `${ECOS_ARCH_PREFIX}objcopy`, `${ECOS_ARCH_PREFIX}nm`, `${ECOS_ARCH_PREFIX}objdump`.
- Environment variable `ECOS_REPOSITORY`.
- Companion script `ecos_clean.cmake`.
- Assumes source-side `ecos/${ECOS_CONFIG_FILE}` exists.

## Integration Points
- Designed for legacy embedded projects whose `CMakeLists.txt` mostly declare sources and then call `ECOS_ADD_EXECUTABLE`.
- Produces generated linker scripts and eCos installation trees under the binary directory.
- Extends directory clean behavior with `ADDITIONAL_CLEAN_FILES`.

## Risks
- It mutates global compiler, linker, and build-type variables instead of using target-scoped properties, so it is invasive.
- Command strings are shell-heavy and platform-sensitive.
- Assumes source layout conventions (`../ProjectSources.txt`, `ecos/` subdir).
- Missing tools or repository state cause configure-time `SEND_ERROR`s.
- The custom `CUSTOM_ECOS_BUILD` flow bypasses standard generator abstractions and may not compose well with modern CMake features.

## Test/Build Signals
- Emits configure-time status for `ecosconfig` and `ECOS_REPOSITORY`.
- Build graph exposes generated `ecos/makefile`, `target.ld`, executable `.elf`, converted binary formats, and optional listing output.
- Failures typically appear either during configure validation or custom-command execution.
