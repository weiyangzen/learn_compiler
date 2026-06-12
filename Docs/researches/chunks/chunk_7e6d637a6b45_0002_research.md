# Chunk Research: chunk_7e6d637a6b45_0002

Source: `sources/gcc/libcc1/configure`
Line range: 8996-17097

## Scope

This chunk covers the middle-to-late body of the generated `configure` script for `libcc1`. It starts inside libtool's C shared-library/linker host matrix and ends inside generated `config.status` setup, while the script is building the AWK substitution program for `CONFIG_FILES`. The code is generated shell from Autoconf, Automake, and Libtool, with a smaller project-specific section for libcc1 options, warning flags, socket libraries, CET, Darwin dynamic lookup, and plugin enablement.

## APIs and Interfaces

- Command-line options consumed in this chunk include `--enable-darwin-at-rpath`, `--with-gnu-ld`, `--enable-cet`, `--with-gcc-major-version-only`, `--enable-werror-always`, and `--enable-plugin`.
- Compiler/linker tool variables used or configured include `CC`, `CXX`, `CXXCPP`, `LD`, `LDCXX`, `GCC`, `GXX`, `CFLAGS`, `CXXFLAGS`, `CPPFLAGS`, `LDFLAGS`, `LIBS`, `STRIP`, `NM`, `OBJDUMP`, `AR`, `RANLIB`, `SED`, `GREP`, `EGREP`, `AWK`, and `MAKE`.
- Libtool output variables set in this range include `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `module_expsym_cmds`, `hardcode_*`, `whole_archive_flag_spec`, `export_dynamic_flag_spec`, `allow_undefined_flag`, `no_undefined_flag`, `runpath_var`, `shlibpath_var`, `library_names_spec`, `soname_spec`, `finish_cmds`, `postinstall_cmds`, `old_striplib`, `striplib`, and their `_CXX` tagged equivalents.
- Automake/configure outputs set here include `CXXDEPMODE`, `am__fastdepCXX_TRUE/FALSE`, `DARWIN_DYNAMIC_LOOKUP_TRUE/FALSE`, `ENABLE_PLUGIN_TRUE/FALSE`, `CONFIG_STATUS_DEPENDENCIES`, `DEFS`, `LIBOBJS`, `LTLIBOBJS`, `WARN_FLAGS`, `WERROR`, `CET_HOST_FLAGS`, `gcc_version`, `libsuffix`, and `pluginlibs`.
- Header/config defines emitted here include `HAVE_LIBGEN_H` and `HAVE_DECL_BASENAME`.
- Generated output targets registered in this chunk are `libtool` as a `CONFIG_COMMANDS` entry and `Makefile` as a `CONFIG_FILES` entry. The generated `config.status` argument dispatcher also recognizes `cc1plugin-config.h`, `depfiles`, `libtool`, and `Makefile`.

## Control Flow

- Lines 8996-10860 finish C-language libtool shared-library setup. The code branches primarily on `with_gnu_ld`, `host_os`, `host_cpu`, `cc_basename`, and compiler/linker probes, then assigns platform-specific shared-library commands, symbol export commands, hardcoding policy, runtime path behavior, dynamic linker names, and library naming patterns.
- GNU linker paths cover ELF-like systems, Solaris, SCO, SunOS, NetBSD, GNU/Linux, uClinux FDPIC, and others. Non-GNU linker paths cover AIX, AmigaOS, Darwin, FreeBSD, HP-UX, IRIX, OpenBSD, OS/2, OSF, Solaris, SysV, VxWorks, and many legacy targets.
- Darwin handling appears in both C and C++ paths. It normalizes `enable_darwin_at_rpath`, rejects `@rpath` on pre-10.5 targets, forces it for Darwin 15/macOS 10.11 and later defaults, and sets `archive_cmds`/`module_cmds` to use `-dynamiclib`, bundles, install names, exported-symbol files, and optional `dsymutil`.
- Lines 10951-11596 compute `hardcode_action`, adjust `enable_fast_install`, probe `dlopen` mechanisms, test `dlopen` of self and statically linked self where possible, configure library stripping commands, and report whether shared/static libraries will be built.
- Lines 11617-15085 enter the C++ libtool tag setup. The script finds a C++ compiler, checks whether it is GNU C++, assigns default `CXXFLAGS`, detects dependency generation mode via `depcomp`, validates `CXXCPP`, initializes `_CXX` libtool variables, finds the C++ linker, determines shared-library support, parses verbose C++ link output for predeps/postdeps, chooses PIC/static/linker-wrapper flags, validates PIC/static/`-c -o`, computes C++ export symbol commands, checks whether `-lc` must be explicit, repeats dynamic-linker characterization for the C++ tag, computes `hardcode_action_CXX`, then restores the saved C compiler/linker state.
- Lines 15095-15313 set `visibility` for GNU C++, parse and test Intel CET support on x86 GNU/Linux hosts, and set `CET_HOST_FLAGS` only when CET is enabled and supported. Some CET tests compile, link, and, when not cross-compiling, run temporary executables.
- Lines 15316-15360 check for `libgen.h`, check declaration of `basename`, derive `gcc_version` from `../gcc/BASE-VER`, and declare `BASE-VER` as a config-status dependency.
- Lines 15369-15437 probe `-W` and `-Wall` support into `WARN_FLAGS` and conditionally add `-Werror` to `WERROR` for `--enable-werror-always`.
- Lines 15449-15569 derive `libsuffix` from `$CXX -print-multi-os-directory` for GNU C++, then probe socket support and append required `-lsocket` and/or `-lnsl` libraries to `LIBS`.
- Lines 15571-15811 set Darwin dynamic lookup conditionals and decide whether libcc1 plugin support is enabled. The plugin logic handles MinGW specially, tests exported symbols and `-rdynamic`, searches for `dlopen`, verifies `-fPIC -shared`, and requires `socketpair`, `select`, and `fork`. Explicit `--enable-plugin` failures are fatal; default plugin enablement silently degrades to disabled.
- Lines 15814-17097 begin final output generation: `Makefile` is registered, the configure cache is written or updated, `LIBOBJS`/`LTLIBOBJS` are normalized, Automake conditionals are checked for definition, `config.status` is created, M4sh helper functions are embedded, all substitution and libtool variables are quoted for delayed evaluation, config target dispatch is generated, a temporary directory is created, and the `CONFIG_FILES` AWK substitution machinery is started.

## State and Data

- The chunk mutates global configure state heavily. The most important persistent outputs are libtool's C and C++ configuration variables, compiler/linker feature cache variables, Automake conditionals, `LIBS`, and generated `config.status` content.
- Temporary state is repeatedly saved and restored around probes: examples include `save_LDFLAGS`, `save_LIBS`, `save_CPPFLAGS`, `save_CFLAGS`, `saved_CXXFLAGS`, `lt_save_CC`, `lt_save_LD`, `lt_save_GCC`, `lt_save_with_gnu_ld`, and `lt_save_path_LD`.
- Cache variables follow Autoconf naming conventions, such as `lt_cv_*`, `ac_cv_*`, `am_cv_*`, and `libcc1_cv_*`. These prevent rerunning probes and are later serialized to `confcache`.
- Build capability state is represented by booleans or tri-state-like values: `can_build_shared`, `enable_shared`, `enable_static`, `enable_fast_install`, `enable_dlopen`, `enable_dlopen_self`, `enable_dlopen_self_static`, `enable_cet`, `may_have_cet`, `have_cet`, `enable_plugin`, `plugin_check`, and `darwin_dynamic_lookup`.
- The C++ libtool tag temporarily aliases `CC` to `CXX`, `GCC` to `GXX`, and `LD` to a C++ linker candidate. It restores the C tag values before continuing with libcc1-specific checks.
- `config.status` generation serializes many computed variables using delayed shell quoting, then produces substitution AWK code that maps `@VAR@` tokens to configured values.

## Dependencies

- The chunk depends on initialization and probes from earlier lines: shell helpers (`as_fn_error`, `as_fn_append`, `ac_fn_c_try_*`, `ac_fn_cxx_try_*`, header/function check helpers), host/build/target triplets, compiler defaults, libtool defaults, `lt_cv_ld_force_load`, `_lt_dar_allow_undefined`, `_lt_dar_export_syms`, `_lt_dsymutil`, `supports_anon_versioning`, `lt_simple_*_test_code`, `am_depcomp`, `AMDEP_TRUE/FALSE`, and C libtool state.
- Platform probes depend on external programs: compilers, linkers, `dump` on AIX, `objdump`, `nm`, `strip`, `ldconfig`, `awk`, `sed`, `grep`, `diff`, `mktemp`, `mkdir`, `tr`, `sort`, and sometimes `strings`, `find`, `cygpath`, `emxexp`, `a2ixlibrary`, or platform-specific toolchain commands.
- The libcc1 project-specific checks depend on `../gcc/BASE-VER`, GCC-provided `gcc_cv_nm` and `gcc_cv_objdump` values on some cross/native combinations, `ac_cv_prog_OBJDUMP`, socket APIs, `dlopen`, shared-object support, and host support for process/socket primitives.
- `config.status` output depends on `ac_subst_vars`, `config_files`, `config_headers`, `config_commands`, `ac_config_targets`, `ac_configure_args`, and the conditional variables validated just before creation.

## Risks and Edge Cases

- This file is generated. Manual edits to the shell output are fragile because regeneration from Autoconf/Automake/Libtool inputs can overwrite them, and small quoting changes can break delayed `eval` semantics.
- The chunk uses many `eval`-built commands and delayed variables in libtool command strings. Incorrect quoting in variables like `archive_cmds`, `postinstall_cmds`, `finish_cmds`, or `sys_lib_*_spec` can become runtime shell injection or mis-substitution bugs during `config.status` or `libtool` execution.
- Cross-compilation changes behavior. Runtime tests for `dlopen` self and CET either report `cross`/unknown or avoid execution paths; plugin support and CET enablement may be conservative or host-biased.
- Platform matrices contain many legacy branches. Some assign `ld_shlibs=no` or leave FIXME comments for unsupported C++ shared library cases, so `can_build_shared` can be disabled depending on host/compiler combinations.
- Darwin `@rpath` logic is sensitive to `MACOSX_DEPLOYMENT_TARGET` and `host_os` version patterns. Incorrect target strings could disable needed rpaths or enable incompatible install names.
- Linux `ld.so.conf` parsing shells out from an `awk` rule for `include` directives. It is generated libtool logic, but it relies on `/etc/ld.so.conf` shape and can produce incomplete search paths for unusual include patterns.
- CET probing mutates `CFLAGS` and `LDFLAGS` and runs binaries on native x86 Linux hosts. Failures may be fatal for explicit `--enable-cet` in later bootstrap stages.
- Plugin enablement is intentionally opportunistic by default. Missing exported symbols, `dlopen`, `-fPIC -shared`, `socketpair`, `select`, or `fork` disables plugin support unless the user explicitly requested it, in which case some failures are fatal.
- `config.status` AWK substitution is generated incrementally and the chunk ends before the `CONFIG_FILES` machinery completes. Any analysis of final output writing must include the next chunk.

## Unresolved Cross-Chunk References

- The chunk begins mid-branch at line 8996. The enclosing libtool C shared-linker `case` and variables initialized before this point are defined in the previous chunk.
- The values and definitions of Autoconf helper functions, compiler probes, `host_os`, `host_cpu`, `build`, `host`, `target`, `ac_aux_dir`, `am_depcomp`, `ac_subst_vars`, and many libtool defaults are established before line 8996.
- `config.status` generation continues after line 17097. The VPATH cleanup, template substitution, header generation, depfile/libtool commands, and final execution of generated commands are outside this chunk.
- The true source of this generated logic is likely `configure.ac`, `Makefile.am`, imported libtool/autoconf macros, and GCC-specific m4 fragments. Those source macros are not visible in this chunk and would be needed to make durable changes.
