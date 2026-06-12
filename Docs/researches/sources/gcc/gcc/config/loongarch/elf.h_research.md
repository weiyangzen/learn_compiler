# Research: sources/gcc/gcc/config/loongarch/elf.h

## Purpose
This header defines the LoongArch ELF backend variant that assumes Newlib-style bare-metal or non-glibc userspace. It sets wchar properties and driver/link specs, especially library grouping around `libc` and `libgloss`.

## Important APIs/Data Structures
- Type macros:
  - `WCHAR_TYPE`
  - `WCHAR_TYPE_SIZE`
- Linker/spec macros:
  - `GNU_USER_LINK_EMULATION`
  - `GNU_USER_TARGET_LINK_SPEC`
  - `LIB_SPEC`
  - `LINK_SPEC`
  - `STARTFILE_SPEC`
  - `ENDFILE_SPEC`
  - `SUBTARGET_CC1_SPEC`

## Control Flow
- The file is purely declarative. GCC expands these macros when constructing compile and link commands for the LoongArch ELF target.
- `GNU_USER_LINK_EMULATION` builds an emulation name from `ABI_GRLEN_SPEC`.
- `GNU_USER_TARGET_LINK_SPEC` emits `"%{shared} -m <emulation>"`.
- `LIB_SPEC` wraps `-lc` and optional `-lgloss` in a linker group, suppressing `-lgloss` when `specs=nosys.specs` is requested.
- `STARTFILE_SPEC` and `ENDFILE_SPEC` select `crt0`, `crtbegin`, and `crtend`.
- `SUBTARGET_CC1_SPEC` only adds `-p` when `-profile` is used.

## Dependencies
- LoongArch target macros defined elsewhere, especially `ABI_GRLEN_SPEC`.
- Newlib/libgloss runtime layout, including `crt0`, `crtbegin`, `crtend`, `libc`, and `libgloss`.
- GCC driver spec expansion infrastructure.

## Integration Points
- Integrates with the LoongArch architecture target to provide a non-glibc ELF runtime model.
- The `LIB_SPEC` grouping addresses circular dependencies between `libc` and `libgloss`, making this file important to successful final linking.
- `SUBTARGET_CC1_SPEC` ties profiling driver flags to compiler-side `-p`.

## Risks
- The file assumes Newlib semantics; using it with another libc or startup layout would likely fail at link time.
- `GNU_USER_LINK_EMULATION` depends on macros outside this file; if ABI naming changes, linker emulation selection may silently drift.
- The library group logic is compact but fragile: removing grouping could reintroduce circular-dependency link failures.

## Test/Build Signals
- Link-time tests for bare-metal or Newlib LoongArch targets should verify `-lc`/`-lgloss` grouping and startup file presence.
- Spec inspection should confirm emulation naming and optional suppression of `-lgloss` under `nosys.specs`.
- The file contains no runtime code; successful driver-spec expansion is the main build signal.
