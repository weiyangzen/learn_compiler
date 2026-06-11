# Research: sources/binutils-gdb/gnulib/configure

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gnulib/configure`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gnulib/configure/chunk-2eaae4e44458-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/binutils-gdb/gnulib/configure/chunk-2eaae4e44458-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/binutils-gdb/gnulib/configure/chunk-2eaae4e44458-00003-of-00004_research.md` |
| 4 | 786432-889823 | `Docs/researches/chunks/sources/binutils-gdb/gnulib/configure/chunk-2eaae4e44458-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-2eaae4e44458-00001-of-00004`

## `sources/binutils-gdb/gnulib/configure`

- Purpose: Generated Autoconf 2.69 `configure` script for the `libgnu` subtree inside `binutils-gdb/gnulib`. This chunk covers bootstrap shell portability, option parsing, cache/log setup, compiler and preprocessor discovery, host/build/target canonicalization, and a large first wave of gnulib feature probes that decide which compatibility wrappers, headers, and substitutions must be enabled.

- Important symbols/configuration: Core shell helpers include `as_fn_error`, `as_fn_mkdir_p`, `as_fn_append`, `as_fn_arith`, and many `ac_fn_c_*` probe functions (`try_compile`, `try_link`, `try_run`, header/type/member/decl checks). High-value state variables are `ac_subst_vars` (huge substitution surface for Makefiles/config headers), `ac_user_opts` (`maintainer_mode`, `plugins`, `largefile`, `year2038`, `threads`, `cross_guesses`, dependency/silent rules), `ac_header_list` and `ac_func_list` (batched probe targets), and `ac_config_headers="config.h:config.in"`. The script writes package macros into `confdefs.h`, appends discovered `HAVE_*`, `REPLACE_*`, `GL_GNULIB_*`, `NEXT_*`, `INCLUDE_NEXT*`, `PRAGMA_*`, and platform knobs like `_GNU_SOURCE`, `_FILE_OFFSET_BITS`, `_TIME_BITS`, `_XOPEN_SOURCE`, `_POSIX_PTHREAD_SEMANTICS`.

- Dependencies visible here: External shell tools include `sed`, `expr`, `grep`/`egrep`, `basename`, `dirname`, `mkdir`, `ln`, `cp`, `rm`, `uname`, `hostname`, and compiler toolchain pieces (`CC`, `CPP`, `AR`, `RANLIB`). It depends on auxiliary build scripts such as `config.guess`, `config.sub`, and `install-sh`. Probe coverage spans many libc and OS headers/functions: sockets (`sys/socket.h`, `ws2tcpip.h`, `arpa/inet.h`), wide-char and locale APIs, filesystem/syscalls (`lstat`, `realpath`, `chown`, `fstatat`, `getcwd`), threading flags, plugin support via `dlfcn.h`/`dlsym`, and large-file / Y2038 behavior.

- Integration role: This is the environment-detection front end for gnulib in the binutils/gdb tree. It normalizes shell/tool behavior, validates build/host/target tuples, decides whether native APIs are usable as-is or need gnulib replacements, and prepares substitution values that downstream `Makefile.in` and `config.h` generation will consume. The chunk shows several binutils/gdb-specific policy hooks, e.g. plugin enablement checks and Solaris logic that can disable large-file support to preserve `procfs` behavior needed by in-tree GDB.

- Risks: This file is generated, huge, and policy-heavy, so manual edits are brittle and likely to be overwritten by Autoconf regeneration. Many results depend on runtime probes, cross-compilation guess policy, host quirks, and toolchain behavior; that creates risk of misdetection on unusual or constrained environments. The script also hardcodes many optimistic defaults such as bulk `HAVE_* = 1` / `REPLACE_* = 0` assignments before or around targeted probes, so understanding which later tests override them is important. Plugin, large-file, and Y2038 branches are especially sensitive because they combine host OS checks with compile/runtime feature tests.

- Study notes: Read this chunk in layers. First, identify the generic Autoconf scaffolding (`as_*`, `ac_fn_*`, option parsing, cache/log traps). Second, map the gnulib policy surfaces: `ac_subst_vars`, `ac_header_list`, `ac_func_list`, `GL_GNULIB_*`, `REPLACE_*`, `NEXT_*`. Third, trace the higher-level decisions: compiler/C standard detection, include-next support, canonical triplets, plugin support, large-file/Y2038 settings, thread model defaults, and header-wrapper generation triggers like `GL_GENERATE_SYS_SOCKET_H` / `GL_GENERATE_ERRNO_H`. Since this is only a partial chunk, treat later effects and final output generation as unresolved until the remaining chunks are inspected.

### Chunk 2: `chunk-2eaae4e44458-00002-of-00004`

## `sources/binutils-gdb/gnulib/configure` (partial chunk)

**Purpose**  
This chunk is generated Autoconf/Gnulib configure logic. Its job is to probe the target compiler, libc, headers, libraries, integer/FP ABI details, locale/thread behavior, and then emit `confdefs.h` macros plus substitution variables that decide whether binutils-gdb uses native facilities or gnulib wrapper/replacement code.

**Important symbols and configuration**
- `GL_GENERATE_ERRNO_H`, `NEXT_ERRNO_H`, `NEXT_AS_FIRST_DIRECTIVE_ERRNO_H` drive wrapper generation for `errno.h`, including hidden errno constants like `EMULTIHOP`, `ENOLINK`, and `EOVERFLOW`.
- `HAVE_*`, `HAVE_DECL_*`, `REPLACE_*`, and `GL_GNULIB_*` are the main decision families. They appear here for `fcntl`, `fnmatch`, math, locale, string, socket, signal, stdio, stdint/inttypes, time, and threading support.
- `NEXT_*_H` and `gl_cv_next_*` cache the resolved system header path for wrapper headers such as `fcntl.h`, `sys/stat.h`, `sys/time.h`, `stdint.h`, `locale.h`, `string.h`, `time.h`, and others.
- Thread/linkage state is carried by `gl_pthread_api`, `LIBPTHREAD`, `LIBPMULTITHREAD`, `LIBTHREAD`, `LIBMULTITHREAD`, and the `USE_POSIX_THREADS` / `USE_ISOC_THREADS` / `USE_WINDOWS_THREADS` defines.
- ABI-sensitive outputs include `WORDS_BIGENDIAN`, `DBL_EXPBIT0_WORD`, `DBL_EXPBIT0_BIT`, `APPLE_UNIVERSAL_BUILD`, `BITSIZEOF_*`, `*_SUFFIX`, `PROMOTED_MODE_T`, and Windows-specific width flags like `WINDOWS_64_BIT_OFF_T`.

**Dependencies**
- Uses standard autoconf helper functions such as `ac_fn_c_try_compile`, `ac_fn_c_try_link`, `ac_fn_c_try_run`, `ac_fn_c_check_decl`, and `ac_fn_c_compute_int`.
- Depends on the compiler/preprocessor (`$CC`, `$ac_cpp`), shell tools (`sed`, `grep`/`$EGREP`), and many system headers.
- May require optional libraries discovered here: `-lm`, `-lpthread`, `-lc_r`, `-lrt`, `-lposix4`, `-lws2_32`, `-lsocket`, `-lnetwork`, `-lnet`.

**Integration role**
- Feeds later generated headers and makefiles by defining portability macros in `confdefs.h`.
- Decides whether gnulib should wrap headers (`GL_GENERATE_*_H`) or replace libc functions (`REPLACE_*`), which directly affects the C sources built later.
- Establishes platform link requirements for math, threading, scheduling, and sockets before final build rules are emitted.

**Risks**
- This is generated code with repeated probe blocks; manual edits would be fragile and likely overwritten.
- Cross-compilation paths frequently fall back to `host_os` guesses, so mis-set triplets can lead to wrong decisions for `frexp`/`frexpl`, `memchr`/`memmem`/`strstr`, locale behavior, or thread library selection.
- Several probes are semantic runtime tests, not just symbol checks: `O_NOFOLLOW`/`O_NOATIME`, `strerror_r`, `malloc(0)`, `mmap`/`mprotect`, endianness, `double` exponent layout, and locale validity. These can fail in constrained or unusual build environments.
- Thread and weak-symbol detection appears multiple times in this chunk; duplication increases the chance of subtle ordering/caching issues when diagnosing configure results.

**Study notes**
- The recurring pattern is: probe -> cache in `gl_cv_*`/`ac_cv_*` -> emit `#define` or substitution variable -> set `REPLACE_*` or `GL_GENERATE_*`.
- High-value areas for ABI/toolchain study in this chunk are `stdint.h`/`inttypes.h` conformance, integer width/suffix computation, endian detection, and `DBL_EXPBIT0_*`.
- The math checks distinguish availability, linkability, and correctness. `frexp`/`frexpl` are good examples of gnulib validating semantics, not just presence.
- The locale/thread sections are policy-heavy and OS-specific; if builds differ across hosts, these branches are likely investigation points.

### Chunk 3: `chunk-2eaae4e44458-00003-of-00004`

## `sources/binutils-gdb/gnulib/configure`

Purpose: this chunk is a generated Autoconf/gnulib probe driver. It decides whether the build should trust host libc/headers or compile gnulib replacements, then records the result in `confdefs.h`, substitution variables, and `GL_COND_OBJ_*` make-conditionals.

Important symbols/configuration:
- Header-wrapper resolution uses `gl_cv_next_*`, `NEXT_*`, and `NEXT_AS_FIRST_DIRECTIVE_*` for `wchar.h`, `wctype.h`, `float.h`, and `netinet/in.h`; this is the `include_next`/absolute-header machinery behind gnulib replacement headers.
- Capability pattern is consistent: `HAVE_*` means usable host support, `REPLACE_*` means wrap/override even if present, `GL_COND_OBJ_*` selects replacement objects, `GL_GNULIB_*`/`GNULIB_TEST_*` advertise enabled modules.
- `gl_LIBOBJS` accumulates replacement objects such as `fnmatch.$ac_objext`, `memmem.$ac_objext`, `realloc.$ac_objext`, `stat-w32.$ac_objext`, `lc-charset-dispatch.$ac_objext`, and `mbtowc-lock.$ac_objext`.
- Library/link flags are discovered into vars like `LIB_CLOCK_GETTIME`, `LIB_GETRANDOM`, `LIB_SELECT`, and `INET_NTOP_LIB`.
- Generated-header toggles include `ALLOCA_H`, `ERRNO_H`, `FLOAT_H`, `FNMATCH_H`, `GLOB_H`, `NETINET_IN_H`, `STDALIGN_H`, `STDBOOL_H`, `STDDEF_H`, `STDINT_H`, and `LIMITS_H`.
- ABI-sensitive probes define types/macros such as `socklen_t`, `ssize_t`, `LDBL_EXPBIT0_WORD`, `LDBL_EXPBIT0_BIT`, `HAVE_STRUCT_STAT_*`, `GETTIMEOFDAY_TIMEZONE`, and `HAVE_VISIBILITY`.

Dependencies:
- Heavy reliance on compiler/preprocessor test helpers like `ac_fn_c_try_compile`, `ac_fn_c_try_link`, `ac_fn_c_try_run`, and `ac_fn_c_check_decl`.
- Shell/tool dependencies visible here include `sed`, `grep`, `wc`, `tr`, `ls`, `mkdir`, `rmdir`, `ln`, and locale-aware runtime execution.
- Platform/library branches cover POSIX libc, glibc, musl, Solaris/AIX/HP-UX/BSDs, MinGW/Windows, pthreads, Winsock, `rt`/`posix4`, `nsl`/`resolv`/`network`, `bcrypt`, `advapi32`, `user32`, and `ws2_32`.

Integration role:
- This chunk is the portability gate for low-level file, directory, locale, socket, wide-char, and stdio behavior that gnulib will normalize before binutils/gdb code is compiled.
- The visible probes directly affect replacements for APIs like `btowc`, `dup/dup2/fcntl`, `fnmatch`, `getcwd`, `getdelim/getline`, `getrandom`, `glob`, `inet_ntop`, `mbrtowc/mbsinit/mbsrtowcs`, `memmem`, `mkdir`, `open/openat`, `readlink`, `rename`, `rmdir`, `select`, `setenv`, `setlocale`, `stat/fstat/fstatat`, and related headers.
- Binary-tooling relevance is high because these choices change header contents, symbol selection, linked support libraries, and semantics of core filesystem/process/network calls used by the toolchain.

Risks:
- Cross-compilation often falls back to `guessing yes/no` by `host_os`/`host_cpu`; a wrong guess can silently select the wrong wrapper or miss a needed replacement.
- Many runtime probes depend on locale availability (`LOCALE_FR`, `LOCALE_JA`, `LOCALE_ZH_CN`, etc.), filesystem edge-case behavior, symlink support, and thread support; failures here can be environmental rather than semantic.
- This is generated code with repeated macro expansions; manual edits are fragile and should usually be made in the originating gnulib/autoconf macros, not here.
- The replacements are not cosmetic: they can alter ABI-adjacent typedefs, header inclusion order, visibility/weak-symbol handling, and semantics of path, fd, locale, and wide-char operations.

Study notes:
- Read this file as macro output, not as hand-written shell. The useful mental model is the recurring decision pipeline: probe -> cache in `gl_cv_*`/`ac_cv_*` -> emit `HAVE_*`/`REPLACE_*` -> enable replacement object/header.
- The `NEXT_*` header logic is central to understanding gnulib wrapper headers.
- The repeated `mbrtowc`/locale checks show how gnulib validates multibyte correctness far beyond symbol presence; mere existence of a libc function is often insufficient here.

### Chunk 4: `chunk-2eaae4e44458-00004-of-00004`

## `sources/binutils-gdb/gnulib/configure`

- **Purpose:** This chunk is the late-stage, generated `configure` logic for gnulib’s `libgnu` subtree. It probes libc/toolchain behavior, decides when gnulib replacement objects are needed, prepares Automake state, and emits `config.status` plus output targets `Makefile.gnulib.inc`, `Makefile`, and `import/Makefile`.

- **Important symbols and configuration flow:**
  - Feature/cache vars: `ac_cv_*`, `gl_cv_*`, `gt_cv_*` store probe results, often with cross-compile “guessing yes/no” fallbacks.
  - Capability/replacement flags: `HAVE_*`, `HAVE_DECL_*`, `REPLACE_*`, `UNDEFINE_STRTOK_R`, `VOID_UNSETENV`.
  - Conditional build toggles: `GL_COND_OBJ_*_TRUE/FALSE` control whether gnulib replacement objects are compiled.
  - Object aggregation: `gl_LIBOBJS` is appended with replacements such as `strerror_r.$ac_objext` and `strstr.$ac_objext`, then normalized into `LIBOBJS`/`LTLIBOBJS` and dependency paths.
  - Header defines: appends `GNULIB_TEST_*`, `GNULIB_STRERROR`, `GNULIB_STRERROR_R_POSIX`, `GNULIB_TEMPNAME`, `HAVE_C_VARARRAYS` or `__STDC_NO_VLA__` into `confdefs.h`.
  - Final generation: `CONFIG_STATUS` is constructed inline as a large self-recreating shell script that substitutes config variables into files and headers.

- **Visible probes in this chunk:**
  - String/runtime behavior: `strchrnul`, `strdup`, `strerror`, `strerror_r`, `strnlen`, `strstr`, `strtok_r`.
  - Time/env APIs: `localtime_r`, `unsetenv`.
  - Language/runtime capability: variable-length arrays.
  - Wide-char funcs: `wmemchr`, `wmempcpy`.
  - Host-specific conditionals: Windows-only mutex/once/recursive-mutex/rwlock object switches for `mingw*`.

- **Dependencies:**
  - C headers used in test snippets: `string.h`, `stdlib.h`, `signal.h`, `unistd.h`, `time.h`, `wchar.h`, `winsock2.h`, `features.h`, `cygwin/version.h`.
  - Shell/build tools: `install`, `strip`, `awk`, `ranlib`, `ar`, `sed`, `grep`, `mktemp`, `mkdir`, `rm`, `ls`, `make`.
  - Autoconf/Automake helpers assumed earlier in the file: `ac_fn_c_try_run`, `ac_fn_c_try_compile`, `ac_fn_c_try_link`, `ac_fn_c_check_func`, `ac_fn_c_check_decl`, `depcomp`, `missing`, `install-sh`.

- **Integration role:**
  - Bridges platform detection to the actual gnulib build by deciding whether system libc is trusted or gnulib shims must be compiled.
  - Produces the substitution state consumed by `config.status`, including path variables, dependency-tracking settings, install commands, and generated header contents.
  - Establishes build-tool ABI expectations indirectly: `AR`, `RANLIB`, `STRIP`, dependency style, and install semantics all affect archive/static-library production.

- **Risks and portability notes:**
  - Cross-compiling relies heavily on heuristics (`guessing yes/no`) keyed on `host_os`, glibc, musl, Cygwin, and MinGW; these can silently misclassify uncommon targets.
  - Several runtime probes encode historical libc bugs: quadratic `strstr`, glibc 2.28 multibyte `strstr`, AIX `strnlen`, HP-UX `localtime_r` signature, non-POSIX `unsetenv`, glibc `strtok_r` issues.
  - This is generated code, not a stable handwritten maintenance point; direct edits are likely overwritten by Autoconf regeneration.
  - Tool sanity checks are strict and can hard-fail configuration on environment oddities (`rm -f` semantics, broken `ls -t`, unsafe path chars, already-configured source dir).

- **Study notes:**
  - Follow the replacement pipeline by tracking `REPLACE_*`/`HAVE_*` -> `GL_COND_OBJ_*` -> `gl_LIBOBJS`/`LIBOBJS` -> generated Makefiles.
  - For header effects, inspect how `confdefs.h` entries are later transformed into `config.status`’s `defines.awk` and then `config.h`.
  - The `config.status` body here is important operationally: it regenerates files, creates depfile placeholders, and embeds substitution/define logic, so it is part of the build system’s executable behavior, not just metadata.
