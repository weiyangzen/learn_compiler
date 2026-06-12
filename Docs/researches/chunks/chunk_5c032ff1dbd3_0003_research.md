# Chunk Research: chunk_5c032ff1dbd3_0003

Source path: `sources/gcc/gcc/configure`  
Line range: 18485-26683

## Scope and Purpose

This chunk is generated Autoconf/libtool shell logic for GCC's `configure` script. It starts inside the libtool setup phase, configures C and C++ libtool tags, discovers host linker and dynamic-loader behavior, emits several configuration defines, then transitions into GCC-specific target tool discovery and assembler/linker feature probes.

The chunk is not a collection of reusable shell functions. Its API surface is the set of configure options it consumes, cache variables it reads/writes, generated files it schedules, and `confdefs.h` preprocessor definitions it appends for later generated headers and Makefiles.

## Configure Inputs and Visible APIs

- Consumes libtool-related configure options:
  - `--enable-static` controls `enable_static`, including package-list handling against `${PACKAGE-default}`.
  - `--with-pic` sets `pic_mode`, defaulting to `default`.
  - `--enable-fast-install` sets `enable_fast_install`, also with package-list handling.
  - `--with-gnu-ld` is parsed again during the C++ tag setup and affects `with_gnu_ld`.
  - `--enable-darwin-at-rpath` is handled in both C and C++ Darwin linker branches, with deployment-target gating.
- Consumes GCC/toolchain options:
  - `--with-darwin-extra-rpath` sets `DARWIN_ADD_RPATH` and `DARWIN_DO_EXTRA_RPATH`, then emits both as defines.
  - `--enable-ld`, `--enable-gold`, and `--with-plugin-ld` influence target linker selection and plugin linker naming.
  - `--enable-gnu-indirect-function` validates `yes` or `no`, defaults from `default_gnu_indirect_function`, and can be forced to `yes` by a RISC-V linker relocation probe.
- Uses Autoconf cache variables extensively, including `lt_cv_objdir`, `lt_cv_path_MAGIC_CMD`, `lt_cv_prog_compiler_*`, `lt_cv_archive_cmds_need_lc`, `lt_cv_dlopen*`, `ac_cv_prog_CXXCPP`, `lt_cv_path_LD`, `lt_cv_prog_gnu_ld`, `gcc_cv_as`, `gcc_cv_ld`, `gcc_cv_nm`, `gcc_cv_objdump`, `gcc_cv_readelf`, `gcc_cv_otool`, `gcc_cv_dsymutil`, and `gcc_cv_as_*`.
- Appends configuration defines visible in this range:
  - `LT_OBJDIR`
  - `DARWIN_DO_EXTRA_RPATH`
  - `DARWIN_ADD_RPATH`
  - `DEFAULT_ASSEMBLER`
  - `DEFAULT_LINKER`
  - assembler feature defines such as `HAVE_GAS_BALIGN_AND_P2ALIGN`, `HAVE_GAS_MAX_SKIP_P2ALIGN`, `HAVE_GAS_LITERAL16`, `HAVE_GAS_SUBSECTION_ORDERING`, `HAVE_GAS_WEAK`, `HAVE_GAS_WEAKREF`, `HAVE_GAS_NSUBSPA_COMDAT`, `HAVE_GAS_BASE64`, and `HAVE_GAS_CV_UCOMP`.
- Schedules generated wrapper/config files through `ac_config_files`, including `as:exec-tool.in`, `collect-ld:exec-tool.in`, and `dsymutil:exec-tool.in` when selected tools are not local in-tree executables.

## Control Flow

- Lines 18485-18639 finish early libtool option/default setup, create or detect the libtool object directory (`.libs` or `_libs`), export `LT_OBJDIR`, and initialize core libtool variables such as `LIBTOOL_DEPS`, `LIBTOOL`, `ofile=libtool`, `can_build_shared=yes`, and `libext=a`.
- Lines 18645-18823 handle platform-specific early state and `file`/`MAGIC_CMD` discovery when `deplibs_check_method` needs file-magic checks. The search honors `ac_tool_prefix`, `PATH`, `/usr/bin`, and `MAGIC_CMD` overrides.
- Lines 18829-20688 configure the default C libtool tag:
  - Sets C test commands and simple test bodies.
  - Records compiler/linker boilerplate diagnostics so later feature probes can distinguish real warnings from normal compiler noise.
  - Determines compiler flags for no-builtin behavior, PIC generation, static linking, `-c -o`, and parallel build locking.
  - Builds a large `case $host_os` matrix for C shared-library linker support, archive commands, symbol-export commands, hardcoding rules, runtime-path behavior, and platform-specific warnings.
  - Tests whether archive commands need explicit `-lc`.
- Lines 20854-21684 compute C dynamic linker characteristics and hardcode policy. This includes GCC search path extraction, host-specific library name patterns, shared-library suffixes, `shlibpath_var`, `sys_lib_search_path_spec`, `sys_lib_dlsearch_path_spec`, `dynamic_linker`, and the final `hardcode_action`. If hardcoding requires relinking or inherited rpaths, `enable_fast_install` is disabled; if shared libraries are off or shlibpath overrides runpath, fast install may be marked needless.
- Lines 21699-22292 handle `dlopen` support, library stripping, and final C shared/static build decisions. `dlopen` detection uses platform defaults, function checks, library checks (`-ldl`, `-ldld`, `-lsvld`), and optional runtime tests for programs that `dlopen` themselves. AIX may force static libraries off when shared libraries occupy the same namespace.
- Lines 22293-24573 switch to the C++ libtool tag:
  - Validates the C++ preprocessor when a usable `CXX` is present.
  - Initializes `_CXX` variants of archive, hardcode, export, and compiler flag variables.
  - Re-discovers the linker for the C++ context and determines GNU ld status.
  - Repeats the platform-specific shared-library matrix for C++, including compiler-specific branches for G++, AIX, Darwin, HP-UX, IRIX, Linux compiler families, OpenBSD, Solaris, and others.
  - Derives C++ predep/postdep objects and library search paths from verbose linker output, then checks PIC/static/`-c -o` support and explicit `-lc` needs.
- Lines 24646-25356 repeat dynamic linker characteristics and hardcode-action computation for the C++ tag. Values are written into C++-specific variables where needed, while some generic variables such as `dynamic_linker`, `shlibpath_var`, and `variables_saved_for_relink` are recalculated in the tag context.
- Lines 25398-25428 emit Darwin rpath configuration defines. `ENABLE_DARWIN_AT_RPATH_TRUE/FALSE` are set for conditional Makefile fragments, while `DARWIN_DO_EXTRA_RPATH` and `DARWIN_ADD_RPATH` are written to `confdefs.h`.
- Lines 25433-25853 identify the target assembler and linker to use for feature probing:
  - Prefer explicit defaults (`DEFAULT_ASSEMBLER`, `DEFAULT_LINKER`), then in-tree `gas`/`ld`, local executables, target tool variables, and finally `PATH` lookup.
  - Special-case Solaris assembler/linker detection and emit `DEFAULT_ASSEMBLER`/`DEFAULT_LINKER` boolean-style defines.
  - Track `ORIGINAL_AS_FOR_TARGET`, `ORIGINAL_PLUGIN_LD_FOR_TARGET`, and `ORIGINAL_LD_FOR_TARGET`.
  - Detect whether the linker is GNU ld, gold, mold, or Wild, and probe an alternate `.gold` linker for split-stack support when gold is not the default.
- Lines 25858-26202 discover target `nm`, `objdump`, `readelf`, `otool`, and `dsymutil`, preferring in-tree or just-built tools before falling back to configured tool variables and `PATH`. It preserves `ORIGINAL_NM_FOR_TARGET` and `ORIGINAL_DSYMUTIL_FOR_TARGET`, and may add `dsymutil:exec-tool.in` to `ac_config_files`.
- Lines 26210-26683 compute assembler flags and probe assembler features. The target-driven flags include Darwin `-arch`, Solaris `-m32/-m64`, generic ELF `--32/--64/--x32`, and AMDGCN object/triple flags. Individual probes assemble short snippets and append feature defines when successful. The chunk ends after computing `gif` and beginning a `confdefs.h` append for the GNU indirect function setting.

## State and Data Dependencies

- Mutates global configure state for later chunks:
  - `enable_static`, `enable_shared`, `enable_fast_install`, `pic_mode`, `can_build_shared`, `need_locks`, `libext`, `shrext_cmds`, `dynamic_linker`, `variables_saved_for_relink`, and many `lt_prog_*` variables.
  - C++ tag variants such as `archive_cmds_CXX`, `archive_expsym_cmds_CXX`, `lt_prog_compiler_pic_CXX`, `lt_prog_compiler_static_CXX`, `hardcode_action_CXX`, and `with_gnu_ld_CXX`.
  - GCC tool variables such as `gcc_cv_as`, `gcc_cv_ld`, `gcc_cv_nm`, `gcc_cv_objdump`, `gcc_cv_readelf`, `gcc_cv_otool`, `gcc_cv_dsymutil`, `gas`, `gnu_ld`, `ld_is_gold`, `ld_is_mold`, and `ld_is_wild`.
- Writes temporary probe files (`conftest.*`, `conftest.s`, `conftest.o`, `conftest.err`, `conftest.exp`, `conftest.er2`, directories such as `conftest/out`) and generally removes them after each probe.
- Temporarily mutates `LIBS`, `LDFLAGS`, `CPPFLAGS`, `CC`, `ac_ext`, `ac_compile`, `ac_link`, `IFS`, and `libdir`, then restores them around probes where required.
- Depends on Autoconf helper functions and variables defined outside this chunk, including `ac_fn_c_try_link`, `ac_fn_cxx_try_link`, `ac_fn_c_check_func`, `ac_fn_cxx_try_cpp`, `as_fn_error`, `as_fn_executable_p`, `$as_echo`, `$GREP`, `$EGREP`, `$SED`, `$AWK`/`awk`, `$RM`, `$NM`, `$LD`, `$OBJDUMP`, `$PATH_SEPARATOR`, and compiler/linker configuration discovered in earlier chunks.

## External Commands and Platform Dependencies

- Uses compiler and linker commands directly: `$CC`, `$CXX`, `$LD`, `gcc -print-prog-name=ld`, `$CC -print-search-dirs`, `$CC -print-multi-os-directory`, `$CC -V`, `$LD -v`, `$LD --help`, and platform-specific commands such as `dump`, `strings`, `ldconfig`, and `otool`/`dsymutil` selection.
- Uses binutils-like tools: assembler (`gcc_cv_as`), linker (`gcc_cv_ld`), `nm`, `objdump`, `readelf`, `strip`, `ar`, and `ranlib`.
- Reads host files in limited probes, such as `/etc/ld.so.conf`, `/usr/bin/objformat`, `/usr/libexec/ld.so`, and Solaris `/usr/ccs/bin/as` or `/usr/ccs/bin/ld`.
- Contains platform matrices for AIX, AmigaOS, BeOS, Cygwin/MinGW/pw32/cegcc, Darwin/rhapsody, FreeBSD/DragonFly, Haiku, HP-UX, Interix, IRIX, Linux/kBSD/kOpenSolaris/GNU/uClinux, NetBSD, OpenBSD, OS/2, OSF, Solaris, SunOS, SYSV variants, VxWorks, QNX, and others.

## Risks and Fragile Areas

- This chunk is generated shell code with extensive shared global state. Small ordering changes can corrupt later libtool tag generation because comments explicitly warn that the macros lack encapsulation and depend on sequence.
- Many probe commands are assembled through `eval` and variable substitution. Incorrect quoting in `archive_cmds`, `hardcode_libdir_flag_spec`, `whole_archive_flag_spec`, or path variables can change configure behavior or run malformed shell.
- Cross-compilation has inherent uncertainty. Runtime probes such as self-`dlopen` return `cross` rather than definitive `yes/no`, and comments state that build-to-target tools are assumed to resemble host-to-target tools when `build != host`.
- Host/tool detection can be affected by `PATH`, user-provided tool variables, in-tree tool presence, and cached values. A stale cache can bypass a probe and feed incorrect linker or assembler capabilities into generated GCC configuration.
- Platform-specific fallbacks deliberately disable shared libraries on some unsupported or risky combinations. Accidental changes to these cases can silently alter whether GCC builds shared support.
- The C and C++ libtool tag sections duplicate similar logic but with different variable names. A one-sided edit can desynchronize C and C++ behavior.
- The chunk ends mid-write of the `GNU_INDIRECT_FUNCTION` define. Any per-file merge must include the next chunk to know the exact macro name/value emitted after the open `cat >>confdefs.h`.

## Unresolved Cross-Chunk References

- The line range starts mid-configure flow. Inputs such as `enable_shared`, `enable_dlopen`, `ltmain`, `lt_cv_prog_gnu_ld`, `deplibs_check_method`, `file_magic_cmd`, `file_magic_test_file`, compiler variables, target triplets, and Autoconf helper definitions are established in earlier chunks.
- The C and C++ libtool state produced here is likely consumed later when the script writes the final `libtool` file and substitutes Makefile variables; that emission is outside this line range.
- `ac_config_files` additions for tool wrappers are only queued here. The actual generation of those files happens later in Autoconf output logic.
- Tool variables discovered here (`ORIGINAL_AS_FOR_TARGET`, `ORIGINAL_LD_FOR_TARGET`, `ORIGINAL_NM_FOR_TARGET`, `ORIGINAL_DSYMUTIL_FOR_TARGET`, `ld_is_gold`, `ld_is_mold`, `ld_is_wild`, assembler feature defines) are used by later GCC configure checks and generated headers outside this chunk.
- The `gif` variable and the open `confdefs.h` append at line 26683 require the following chunk to resolve the final `GNU_INDIRECT_FUNCTION` define and any downstream ifunc handling.
