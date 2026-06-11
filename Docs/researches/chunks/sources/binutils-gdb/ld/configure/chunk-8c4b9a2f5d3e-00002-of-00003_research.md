## `sources/binutils-gdb/ld/configure` (chunk view)

**Purpose**
This chunk is the libtool/autoconf-heavy middle of `ld`’s generated `configure` script. It decides how the host compiler and linker build PIC objects, static objects, shared libraries, and loadable modules for both C and C++, then layers `ld`-specific feature toggles on top: plugins, large-file support, sysroot, gold/libctf/jansson options, ELF security defaults, warnings, and NLS tooling.

**Important symbols and configuration**
- Libtool C probes:
  - `lt_prog_compiler_wl`, `lt_prog_compiler_pic`, `lt_prog_compiler_static`
  - `archive_cmds`, `archive_expsym_cmds`, `module_cmds`
  - `hardcode_*`, `runpath_var`, `shlibpath_var`, `whole_archive_flag_spec`
  - cached results like `lt_cv_prog_compiler_pic_works`, `lt_cv_prog_compiler_c_o`, `lt_cv_archive_cmds_need_lc`
- Libtool C++ mirrors:
  - same variables with `_CXX` suffix, plus `predep_objects_CXX`, `postdep_objects_CXX`, `postdeps_CXX`
- Dynamic loading / plugin gating:
  - `lt_cv_dlopen`, `lt_cv_dlopen_self`, `plugins`, `maybe_plugins`
  - plugin enablement depends on `dlfcn.h` or `windows.h`, `dlsym`, and working `dlopen`-style support
- `ld` feature defaults and knobs:
  - `enable_gold`, `installed_linker`
  - `got_handling` -> `GOT_HANDLING_DEFAULT`
  - compressed debug sections, new dtags, `-z relro`, textrel checks, separate-code, rosegment, mark-plt, GNU TLS tag options, memory-seal
  - execstack / RWX segment warning/error defaults
  - default hash style (`sysv` / `gnu` / `both`)
  - `enable_initfini_array`, `enable_libctf`, optional `jansson`
- Build environment / headers:
  - `ENABLE_CHECKING`, `HAVE_BFD64`, `TARGET_SYSTEM_ROOT_DEFINE`, `HAVE_LC_MESSAGES`
  - `WARN_CFLAGS`, `WARN_CFLAGS_FOR_BUILD`, `NO_WERROR`

**Dependencies visible in this chunk**
- External scripts: `${srcdir}/../bfd/development.sh`, `config.rpath`
- Tools: `sed`, `awk`, `grep`/`egrep`, `nm`, `objdump`, `dump`, `pkg-config`, `msgfmt`, `gmsgfmt`, `xgettext`, `msgmerge`, `strip`
- Headers/libs probed: `dlfcn.h`, `windows.h`, `sys/procfs.h`, `bfd.h`, `locale.h`, `-ldl`, `-ldld`, `-lsvld`, optional `jansson`
- Host filesystem/runtime inputs: `/etc/ld.so.conf`, linker `--help`/`-v`, compiler `-print-search-dirs`

**Integration role**
- Produces the host-specific library/linking model that `ld`’s build will use.
- Controls whether shared libraries and plugins are even possible on the build host.
- Emits config defines and libtool behavior that affect ABI-sensitive outputs: SONAME naming, RUNPATH/RPATH policy, symbol export rules, PIC, default linker hardening/compression behavior, and sysroot semantics.
- Bridges generic libtool probing with `ld`-specific policy choices like `--enable-gold`, `--enable-got`, compressed debug defaults, and optional JSON metadata support via `jansson`.

**Risks / sharp edges**
- Highly environment-sensitive: results depend on host compiler, linker flavor/version, headers, installed tools, and even `/etc/ld.so.conf`.
- Large cross-platform case matrix is fragile; many branches are legacy OS/compiler special cases and can silently bit-rot.
- Duplicate probe blocks are intentional in places (C vs C++ libtool tags) but make the script hard to audit.
- Cross-compiling is only partially handled; some tests degrade to cached/assumed behavior or skip runtime validation.
- Solaris-specific procfs vs large-file logic can disable plugins when GDB-in-tree and native procfs compatibility conflicts.
- If `--enable-jansson` is used and pkg-config/link checks fail, configure hard-errors.
- Shared-library defaults here materially affect ABI/runtime behavior, especially SONAMEs, RPATH/RUNPATH, exported symbols, and `-z` hardening defaults.

**Study notes**
- Read this as generated logic, not hand-maintained shell style; patterns repeat because libtool expands separate C and C++ “tag” machinery.
- The first major half configures C/shared-library mechanics; later sections repeat the same structure for C++ with `_CXX` variables.
- For `ld`-specific research, the highest-signal parts are the later option handlers: `--with-sysroot`, `--enable-gold`, `--enable-got`, hash-style defaults, hardening toggles, `--enable-libctf`, optional `jansson`, and warning policy setup.
- ABI-relevant outputs to track from this chunk: `library_names_spec`, `soname_spec`, `shrext_cmds`, `hardcode_libdir_flag_spec`, `dynamic_linker`, and the default ELF policy macros/config settings.
