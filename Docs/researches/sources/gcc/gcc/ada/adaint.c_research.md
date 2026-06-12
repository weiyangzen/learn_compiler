# Research: sources/gcc/gcc/ada/adaint.c

## Purpose

`adaint.c` is the GNAT Ada runtime's large portability layer. It implements operating-system-facing services for files, paths, timestamps, directory traversal, permissions, process creation/waiting, executable lookup, CPU information, CPU set helpers, and selected platform-specific utilities needed by both the compiler and runtime.

## Important APIs/data structures

- Core state and helpers:
  - `int __gnat_max_path_len`
  - `int __gnat_in_child_after_fork`
  - `int __gnat_use_acl`
  - `int __gnat_size_of_file_attributes`
  - `static const char ATTR_UNSET = 127`
  - `void __gnat_stat_to_attr(int fd, char *name, struct file_attributes *attr)`
- Attribute-cache API:
  - `__gnat_reset_attributes`
  - `__gnat_error_attributes`
  - `__gnat_file_length*_attr`
  - `__gnat_file_exists_attr`
  - `__gnat_is_regular_file_attr`
  - `__gnat_is_directory_attr`
  - `__gnat_is_readable_file_attr`
  - `__gnat_is_writable_file_attr`
  - `__gnat_is_executable_file_attr`
  - `__gnat_is_symbolic_link_attr`
- Time/path/file/process APIs include:
  - `__gnat_current_time`, `__gnat_current_time_string`, `__gnat_to_gm_time`, `__gnat_to_os_time`
  - `__gnat_readlink`, `__gnat_symlink`, `__gnat_stat`, `__gnat_open_*`, `__gnat_tmp_name`, `__gnat_opendir`, `__gnat_readdir`, `__gnat_closedir`
  - `__gnat_portable_spawn`, `__gnat_portable_no_block_spawn`, `__gnat_portable_wait`, `__gnat_portable_no_block_wait`
  - `__gnat_locate_file_with_predicate`, `__gnat_locate_exec`, `__gnat_locate_exec_on_path`
  - `__gnat_number_of_cpus`, `__gnat_cpu_alloc`, `__gnat_cpu_zero`, `__gnat_cpu_set`
  - `__gnat_get_executable_load_address`, `__gnat_kill`, `__gnat_killprocesstree`, `__gnat_set_thread_description`
- Platform abstraction macros shape behavior:
  - large-file macros (`_FILE_OFFSET_BITS`, `GNAT_FOPEN`, `GNAT_STAT`, etc.),
  - path/dir separators,
  - Windows-vs-POSIX feature toggles,
  - optional Linux CPU set support.

## Control flow

The file is organized as a platform-conditional service layer rather than one single algorithm:

- compile-time macros choose OS-specific implementations and constants,
- `__gnat_reset_attributes` initializes a lazy cache object,
- attribute readers call `__gnat_stat_to_attr` on first use, which funnels through `GNAT_FSTAT` or `__gnat_stat` and populates cached existence/type/size/time bits,
- file/path routines wrap native APIs while normalizing return conventions and character encoding details,
- process routines branch sharply by platform, with distinct Windows handle-management and wait logic versus POSIX `fork`/`exec`/`wait` style behavior,
- path-location helpers scan search paths and apply a predicate such as "is executable" or "is regular file",
- CPU helpers either map to `sched.h` primitives on Linux or provide fallback stubs elsewhere,
- late-file utilities expose niche runtime hooks such as executable load-address discovery and process-tree termination.

Two local control-flow patterns matter especially:

- cached attribute access avoids repeated system calls by using `ATTR_UNSET` sentinels in `struct file_attributes`,
- Windows code paths often translate native errors or ACL state into POSIX-like answers used by Ada code.

## Dependencies

- Depends on `adaint.h` for declarations and type contracts.
- Pulls in a broad set of libc and OS headers conditionally, including file APIs, directory APIs, time APIs, process APIs, Windows APIs, and Linux scheduling APIs.
- Uses platform toolchain macros such as `__MINGW32__`, `_WIN32`, `__linux__`, `__vxworks`, `__PikeOS__`, `__APPLE__`, and others.
- Consumed by both GNAT runtime and compiler-side code; the file comments mention compatibility with older GNAT and Ada packages like `Osint`.

## Integration points

- Compiled into `adaint.o`, which `Makefile.rtl` includes in `LIBGNAT_OBJS`.
- Provides the implementation backing the broad API surface declared in `adaint.h`.
- Supports other listed files indirectly:
  - `argv.c` includes `adaint.h`,
  - `adadecode.c` includes `adaint.h`,
  - `affinity.c` complements the CPU-affinity area on a specific OS.
- File attribute sizing is explicitly tied to Ada-side constants in `osint.ads`, making this file part of an Ada/C ABI contract.

## Risks

- The file is highly platform-fragmented; dead or rarely exercised branches can drift unnoticed.
- Many routines normalize errors into GNAT-specific conventions, so subtle mismatches with native API semantics can leak upward as incorrect Ada behavior.
- Attribute caching requires correct initialization and invalidation discipline; callers that reuse a cache across state changes can observe stale answers.
- Several comments acknowledge limitations, such as poor handling for files larger than 2 GB in some code paths and uncertainty around `readdir_r` support.
- Windows ACL, handle tracking, and process management are sufficiently stateful to be risk hotspots for leaks or inconsistent access answers.

## Test/build signals

- `__gnat_size_of_file_attributes` is an explicit runtime/build consistency signal for Ada-side `File_Attributes_Size`.
- The source contains many compile-time platform gates; successful builds on a target are themselves a strong signal that the correct branch is available.
- `Makefile.rtl` includes `adaint.o` in the mandatory runtime C object set, so runtime builds always exercise compilation of this file.
- Comments document behavior-sensitive areas such as large-file support, ACL use, and compatibility shims, which are likely regression-test targets even though no standalone tests are embedded here.
