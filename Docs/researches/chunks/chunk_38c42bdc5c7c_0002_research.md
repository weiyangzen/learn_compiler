# Chunk Research: chunk_38c42bdc5c7c_0002

Source path: `sources/gcc/libitm/configure`  
Line range: 8959-17287

## Scope

This chunk is a generated Autoconf/Libtool shell-script section. It starts at the tail of a header check, then runs most of Libtool's C and C++ tag configuration, and finally returns to libitm-specific feature checks for headers, integer types, mmap support, endianness, pthreads, Linux futexes, and the beginning of the thread-local storage runtime probe. The range ends mid-C test program at line 17287.

## APIs And Generated Interfaces

- Public configure options handled here:
  - `--enable-shared`, `--enable-static`, and `--enable-fast-install` normalize per-package yes/no/list arguments into `enable_shared`, `enable_static`, and `enable_fast_install`.
  - `--with-pic` sets `pic_mode`.
  - `--enable-darwin-at-rpath` controls Darwin install names using `@rpath`.
  - `--enable-maintainer-mode` sets `USE_MAINTAINER_MODE`, `MAINTAINER_MODE_TRUE`, `MAINTAINER_MODE_FALSE`, and `MAINT`.
  - `--enable-linux-futex` accepts `yes`, `no`, or `default`.
  - `--enable-tls` accepts `yes` or `no`, defaulting to `yes`.
- Generated config definitions emitted into `confdefs.h` include `HAVE_DLFCN_H`, `LT_OBJDIR`, `STDC_HEADERS`, `TIME_WITH_SYS_TIME`, `STRING_WITH_STRINGS`, selected `HAVE_*` header/function macros, `SIZEOF_*` macros, `HAVE_MMAP_FILE`, `HAVE_MMAP_DEV_ZERO`, `HAVE_MMAP_ANON`, `WORDS_BIGENDIAN`, `AC_APPLE_UNIVERSAL_BUILD`, and `HAVE_BROKEN_POSIX_SEMAPHORES`.
- Generated config commands are appended through `ac_config_commands="$ac_config_commands libtool"` and later `gstdint.h`, causing later chunks to materialize `libtool` and `gstdint.h`.
- The chunk relies on Autoconf helper APIs defined outside this chunk, including `ac_fn_c_check_header_compile`, `ac_fn_c_check_header_mongrel`, `ac_fn_c_check_func`, `ac_fn_c_check_type`, `ac_fn_c_try_compile`, `ac_fn_c_try_link`, `ac_fn_c_try_run`, `ac_fn_c_compute_int`, `ac_fn_cxx_try_cpp`, and `ac_fn_cxx_try_link`.

## Control Flow

- Lines 8959-8981 finish header probing for `dlfcn.h`, defining `HAVE_DLFCN_H` when compilation succeeds.
- Lines 8988-9185 initialize Libtool options and object-directory state. They default dynamic loading and Win32 DLL support off, parse shared/static/fast-install flags, set `LIBTOOL_DEPS`, force the repository-local `libtool`, choose `.libs` or `_libs` for `LT_OBJDIR`, and apply an AIX `COLLECT_NAMES` workaround.
- Lines 9202-10029 initialize the C tag and test compiler capabilities. They set defaults for `CC`, `LTCC`, `LTCFLAGS`, `LD`, and `ac_objext`; derive `cc_basename`; optionally locate the `file` command for `file_magic` dependency checks; build compile/link boilerplate samples; choose and test `-fno-builtin`, `-fno-rtti`, `-fno-exceptions`, PIC flags, static link flags, and `-c -o`; and fall back to hard-link locking warnings when needed.
- Lines 10036-11241 build the C linker model. The large `case $host_os` tree chooses shared-library commands, export-symbol commands, hardcode/runpath behavior, undefined-symbol policy, whole-archive behavior, and platform-specific library conventions for GNU ld and native linkers. It then determines whether `-lc` must be added explicitly to archive commands.
- Lines 11399-12229 determine C dynamic-linker characteristics and hardcode behavior. The script extracts GCC library search directories, initializes shared-library naming variables, selects per-host dynamic linker/version naming rules, possibly probes Linux `DT_RUNPATH` behavior with `objdump`, and derives `hardcode_action` plus fast-install implications.
- Lines 12236-12738 perform optional dynamic loading checks. Because `enable_dlopen` was initialized to `no` earlier in this chunk, the normal path here sets `enable_dlopen`, `enable_dlopen_self`, and `enable_dlopen_self_static` to `unknown`; if enabled by earlier context, it can probe `load_add_on`, `LoadLibrary`, `dlopen`, `dyld`, `shl_load`, and `dld_link`, including executable self-dlopen tests.
- Lines 12756-12837 detect library stripping support and finalize whether shared/static libraries will be built for the C tag, including AIX-specific shared/static namespace handling.
- Lines 12846-15927 configure the C++ Libtool tag when a usable `CXX` exists. This includes C++ preprocessor sanity checks, C++-specific linker discovery, shared-library command selection, compiler pre/post dependency extraction from verbose link output, C++ PIC/static/`-c -o` probes, export-symbol command selection, `-lc` checks, dynamic-linker characteristics, hardcode-action computation, and restoration of the C compiler/linker environment.
- Lines 15940-15984 register the `libtool` config command, set Darwin conditional make variables, parse maintainer mode, and set `libtool_VERSION=1:0:0`.
- Lines 15987-16178 check standard C headers, `time.h`/`sys/time.h`, `string.h`/`strings.h`, and individual headers: `unistd.h`, `semaphore.h`, `sys/time.h`, `sys/auxv.h`, and `malloc.h`.
- Lines 16183-16579 locate a usable integer-type header for generated `gstdint.h`. The control flow tries complete `stdint.h`/`inttypes.h` variants, incomplete variants, `u_intXX_t` styles, and finally manual size detection, appending size macros and scheduling `gstdint.h` generation.
- Lines 16584-16722 detect mmap capabilities. If `sys/mman.h` or `mmap` is missing, all mmap modes are disabled; otherwise host blacklists and a compile probe for `MAP_ANON`/`MAP_ANONYMOUS` determine file, `/dev/zero`, and anonymous mmap support.
- Lines 16725-16947 determine endianness through Apple universal build detection, `sys/param.h`, `limits.h`, object-file string scanning while cross-compiling, or a runtime union test.
- Lines 16952-17006 require pthread support, preferring `-pthread` and falling back to `-lpthread`, then check `strtoull`, `memalign`, `posix_memalign`, and `getauxval`.
- Lines 17009-17125 mark Darwin POSIX semaphores as broken and decide Linux futex support from target pattern, user option, syscall availability, `pthread_tryjoin_np`, and a warning path for non-NPTL systems.
- Lines 17128-17287 start the TLS support check. The cross-compile branch uses link-only `__thread` tests, optional shared-object link tests, and restored `CFLAGS`/`LDFLAGS`; the native branch starts with run tests for `__thread`, static linking, and pthread-linked TLS isolation. The chunk ends inside the pthread TLS runtime test.

## State And Side Effects

- The script mutates many global shell variables consumed by later Libtool generation: `enable_shared`, `enable_static`, `enable_fast_install`, `pic_mode`, `LIBTOOL`, `LIBTOOL_DEPS`, `objdir`, `can_build_shared`, `libext`, `with_gnu_ld`, `lt_prog_compiler_*`, `archive_cmds`, `archive_expsym_cmds`, `hardcode_*`, `runpath_var`, `shlibpath_var`, `library_names_spec`, `soname_spec`, `sys_lib_search_path_spec`, `sys_lib_dlsearch_path_spec`, `variables_saved_for_relink`, `striplib`, and `old_striplib`.
- C++ tag variables are maintained separately with `_CXX` suffixes, including `archive_cmds_CXX`, `postdeps_CXX`, `compiler_lib_search_dirs_CXX`, `lt_prog_compiler_pic_CXX`, `hardcode_action_CXX`, `LD_CXX`, and `GCC_CXX`.
- Temporary files and directories are repeatedly created and removed: `conftest.*`, `conftest`, `conftest.err`, `conftest.exp`, `out/`, `.libs`, object/executable probes, and platform-specific temporary export/version files embedded in generated command strings.
- The chunk temporarily changes `CFLAGS`, `CPPFLAGS`, `LDFLAGS`, `LIBS`, `CC`, `LD`, `GCC`, `CXXCPP`, `ac_ext`, `ac_compile`, and `ac_link`, generally saving and restoring them around tests. Some deliberate final state remains, such as `LIBS` gaining `-lpthread` if needed.
- Output is written to `confdefs.h`, `config.log` via file descriptor 5, and configure stdout/stderr via `$as_echo`. The generated command variables later drive actual `libtool` script emission outside this chunk.

## Dependencies

- Shell tools: `sed`, `awk`, `grep`/`egrep`, `sort`, `uniq`, `diff`, `expr`, `tr`, `ln`, `touch`, `mkdir`, `rmdir`, `chmod`, `strings`, `dump`, `objdump`, `ldconfig`, `file`, `nm`, `ar`, `ranlib`, and platform tools such as `a2ixlibrary`, `cygpath`, `emxexp`, `emximp`, and vendor compilers when relevant.
- Compiler/linker behavior: GCC/G++, vendor C/C++ compilers, GNU ld/native ld, Apple linker behavior, `-print-search-dirs`, `-print-multi-os-directory`, `-print-prog-name=ld`, verbose link output formats, PIC/static options, and shared-library support.
- System headers and APIs: `dlfcn.h`, standard C headers, `sys/time.h`, `strings.h`, `stdint.h`, `inttypes.h`, `sys/inttypes.h`, `sys/mman.h`, `sys/syscall.h`, `unistd.h`, `pthread.h`, `semaphore.h`, `sys/auxv.h`, `malloc.h`, `dlopen`-family APIs, `mmap`, pthread creation/join APIs, futex/gettid syscalls, and `__thread` TLS support.
- Host/target triplet variables control most branches: `host`, `host_os`, `host_cpu`, `host_vendor`, `target`, `with_multisubdir`, `MACOSX_DEPLOYMENT_TARGET`, `HPUX_IA64_MODE`, `cross_compiling`, and user-supplied configure cache variables.

## Risks

- This is generated configure code with dense global state and ordering assumptions. Moving tests or changing variable names can corrupt Libtool output because many later checks depend on values set earlier in this chunk.
- Many platform branches are historical or rarely exercised. Fixes for one OS/compiler combination can silently break another because `archive_cmds*` strings are shell fragments evaluated later by libtool.
- Several probes infer correctness from warnings matching previously captured boilerplate. Different compiler diagnostics, localized messages, or wrapper tools can produce false negatives.
- The C++ dependency extraction parser depends on verbose link output token order and the appearance of `conftest.$objext`; compiler output format changes can misclassify predeps, postdeps, or library search paths.
- Host blacklists for mmap, futexes, semaphores, and runpath behavior encode assumptions rather than full runtime verification. Cross builds especially rely on compile/link success and host pattern guesses.
- The pthread detection mutates `LIBS` with `-lpthread` on fallback. If a later check expects pristine libraries, behavior depends on this side effect.
- Darwin `@rpath` defaults depend on deployment target and host OS string matching. Incorrect target strings can create install names incompatible with the deployment target.
- The line range ends in the middle of a runtime TLS test, so the final `gcc_cv_have_tls` result and any resulting macro/conditional writes are outside this chunk.

## Unresolved Cross-Chunk References

- Lines before 8959 define the Autoconf helper functions, initial compiler variables, `save_CFLAGS`, `ltmain`, `need_locks`, tool variables (`AR`, `NM`, `OBJDUMP`, `STRIP`, etc.), and earlier header/cache state used here.
- The chunk begins inside a header-check loop, so the complete list of headers being checked before `dlfcn.h` is in the previous chunk.
- The actual `libtool` and `gstdint.h` config-command bodies are registered here but emitted later, outside this range.
- The TLS runtime test that starts at lines 17267-17287 continues in the next chunk; the final TLS decision, possible `HAVE_TLS`-style definitions, and post-test `CFLAGS` restoration need the following chunk.
- Later configure output substitution, Makefile conditionals, and generated file creation consume the state accumulated here but are not visible in this chunk.
