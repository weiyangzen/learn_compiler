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
