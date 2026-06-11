## `sources/binutils-gdb/gdb/configure`

Purpose: visible portion of GDB’s generated `configure` script (`GNU Autoconf 2.69`) that bootstraps a portable build. It normalizes shell behavior, parses user options, probes host/build/target/toolchain capabilities, emits `confdefs.h` defines, and sets up Automake/Libtool variables before later Makefile/config-status generation.

Important symbols/configuration:
- Core shell helpers: `as_fn_unset`, `as_fn_set_status`, `as_fn_exit`, `as_fn_mkdir_p`, `as_fn_append`, `as_fn_arith`, `as_fn_error`.
- Autoconf probe helpers: `ac_fn_c_try_compile`, `ac_fn_c_try_link`, `ac_fn_c_try_run`, `ac_fn_c_try_cpp`, C++ equivalents, and header/type/decl/member/function check wrappers.
- Build metadata and substitution lists: large `ac_subst_vars`, `ac_user_opts`, `ac_precious_vars`, `ac_subdirs_all='testsuite gdbtk'`.
- User-visible options in this chunk include major GDB toggles such as `--enable-plugins`, `--enable-gdb-dwarf-support`, `--with-python`, `--with-guile`, `--with-debuginfod`, `--with-expat`, `--with-lzma`, `--with-zstd`, `--enable-sim`, `--enable-libbacktrace`, `--enable-libctf`, `--enable-unit-tests`.
- Configuration outputs started here: `config.h:config.in`, `confdefs.h`, `config.log`, cached `ac_cv_*` results, and many substituted tool/library variables (`CC`, `CXX`, `LD`, `NM`, `OBJDUMP`, `AR`, `RANLIB`, `LLVM_CONFIG`, `DSYMUTIL`, etc.).

Dependencies and probes visible here:
- Shell/tool dependencies: `sh`, `sed`, `grep`/`egrep`/`fgrep`, `expr`, `basename`, `dirname`, `mkdir`, `ln`, `cp`, `rm`, `awk`.
- Compiler/toolchain discovery: C/C++ compilers, preprocessor, linker, `nm`, `objdump`, `strip`, `ranlib`, `ar`, `llvm-config`, Darwin tools (`dsymutil`, `nmedit`, `lipo`, `otool`, `otool64`).
- Build triplet machinery: `config.guess`, `config.sub`, `install-sh`.
- Platform/library feature checks: headers like `dlfcn.h`, `windows.h`, `minix/config.h`; library search for `dlsym`; large-file feature macros; libtool platform/linker behavior; Clang/LTO plugin discovery (`LLVMgold.so`, `liblto_plugin.so` family).

Integration role:
- This script is the top-level gatekeeper between the source tree and the generated build system for GDB.
- It decides canonical `build/host/target`, detects cross-compilation, configures plugin support, large-file policy, and libtool archive/shared-library mechanics, then feeds those results into later `config.status`/Makefile generation.
- It also coordinates subdirectories (`testsuite`, `gdbtk`) and exposes many package/library knobs that downstream make fragments rely on.

Risks and sharp edges:
- Generated file: manual edits are brittle and usually should be made in `configure.ac`/m4 inputs instead.
- Strong environment sensitivity: cached `ac_cv_*` values and “precious” vars can invalidate subsequent runs; script explicitly errors on changed cached env.
- Cross-build complexity: many fallback paths warn when using unprefixed tools; misdetected `cross_compiling`, `LD`, `NM`, or plugin-capable `AR/RANLIB` can skew the build.
- Platform-specific policy is embedded inline, e.g. Solaris large-file vs procfs compatibility and Darwin linker/tool behavior; these conditionals are high regression risk.
- Plugin support is contingent on `dlopen`-style host capability and working `dlsym`; LTO plugin injection into `AR`/`RANLIB` is fragile across toolchains.

Study notes:
- The file is best read as layered phases: shell normalization -> option parsing -> cache/site loading -> compiler/tool discovery -> host/target canonicalization -> feature probes -> libtool setup.
- The long `ac_subst_vars`/`ac_user_opts` lists are a compact index of what the build system cares about.
- The visible chunk ends in the middle of libtool’s compiler capability checks (`-c -o` support), so later shared-library/link-mode decisions are not shown here.
