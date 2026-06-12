# Research: sources/gcc/gcc/ada/adaint.h

## Purpose

`adaint.h` is the master C header for GNAT's OS interface layer. It defines portability macros, the shared `file_attributes` cache structure, and a very broad set of runtime/compiler service declarations implemented primarily in `adaint.c` and related C support files.

## Important APIs/data structures

- Encoding constants:
  - `Encoding_UTF8`
  - `Encoding_8bits`
  - `Encoding_Unspecified`
- Large-file abstraction macros:
  - `GNAT_FOPEN`, `GNAT_OPEN`, `GNAT_STAT`, `GNAT_FSTAT`, `GNAT_LSTAT`, `GNAT_STRUCT_STAT`
- Scalar types:
  - `typedef long long OS_Time`
  - `#define __int64 long long`
- `struct file_attributes`:
  - `error`
  - cached boolean-like flags for existence, readability, writability, executability, link/regular/directory classification
  - `timestamp`
  - `file_length`
- Key declaration families:
  - time conversion and clock functions,
  - filesystem open/stat/path/directory helpers,
  - cached attribute accessors,
  - permission mutators,
  - process spawning/waiting,
  - argument/environment access,
  - portable I/O helpers,
  - large-file stream positioning,
  - Linux CPU-set primitives,
  - Windows child-handle management,
  - GCC/runtime capability queries like `get_gcc_version`, `__gnat_binder_supports_auto_init`, and `__gnat_get_executable_load_address`.
- `xstrdup(S)` macro when `IN_RTS` is defined.

## Control flow

The header's control flow is preprocessor-driven:

- choose the large-file ABI mapping based on libc/OS family,
- expose Windows-only declarations under `_WIN32`,
- expose Linux/Android lightweight-process and CPU-set declarations under `__linux__`/`__ANDROID__`,
- expose runtime-only helpers like `xstrdup` under `IN_RTS`.

At runtime, this file contributes no executable behavior; it defines the compile-time contract that implementations must satisfy.

## Dependencies

- Includes `sys/stat.h`, `stdio.h`, and `dirent.h`.
- Includes `mingw32.h` on Windows/Cygwin builds.
- Includes `<sched.h>` for Linux CPU set declarations.
- Relies on many platform macros set by the compiler and surrounding GNAT build.

## Integration points

- Shared by multiple Ada runtime C files including `adaint.c`, `argv.c`, and `adadecode.c`.
- Forms the Ada/C boundary for packages that depend on OS services, file attributes, command-line access, process creation, and low-level runtime capabilities.
- The comment about `File_Attributes_Size` ties this header directly to Ada definitions in `osint.ads`.

## Risks

- The header is large and multi-purpose, so small ABI changes can ripple widely through the runtime and compiler.
- The large-file mapping logic is manually curated per platform and may lag new libc/OS variants.
- Some declarations expose raw pointers, caller-owned buffers, and loosely specified return/error conventions, which increases misuse risk.
- Duplicated declarations like `__gnat_dup`/`__gnat_dup2` appear in multiple thematic groups, which can make maintenance noisier even if benign to the compiler.

## Test/build signals

- Platform-specific macro branches are direct build signals: a target only sees the declarations relevant to its ABI.
- The explicit warning about `struct file_attributes` size is a strong ABI/test signal for Ada interoperability.
- Presence of declarations for command-line, CPU, and process helpers indicates these functions are expected to be linked from the runtime support objects listed in `Makefile.rtl`.
