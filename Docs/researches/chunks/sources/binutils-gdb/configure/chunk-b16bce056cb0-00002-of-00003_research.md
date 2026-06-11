## `sources/binutils-gdb/configure`

- **Purpose:** This chunk is the top-level orchestration core of a generated Autoconf `configure` script for a combined binutils/GCC-style tree. It decides which language frontends and subdirectories are buildable, computes bootstrap/stage1 policy, derives host/target tool paths and flags, and prepares per-subdir configure arguments.

- **Important symbols / configuration:**
  - `missing_rust_dynlibs`, `CRAB1_LIBS`: probe `dlopen` and `pthread_create` to decide whether Rust can be enabled and which extra host libs are needed.
  - `host_libs_picflag`: forces in-tree host deps to use PIC when `host_shared` or `host_pie` is on.
  - `stage1_languages`, `bootstrap_target_libs`, `enable_languages`, `enable_stage1_languages`, `new_enable_languages`, `missing_languages`, `potential_languages`: central language-selection state.
  - `enabled_target_libs`, `disabled_target_libs`, `noconfigdirs`, `skipdirs`, `notsupp`: drive which subprojects are configured vs suppressed.
  - `with_target_bdw_gc*`, `enable_objc_gc`: ObjC GC / Boehm GC path validation.
  - `gcc_cv_tool_dirs`, `copy_dirs`, `SYSROOT_CFLAGS_FOR_TARGET`, `DEBUG_PREFIX_CFLAGS_FOR_TARGET`, `CFLAGS_FOR_TARGET`, `CXXFLAGS_FOR_TARGET`: target compiler search paths and default target build flags.
  - `target_makefile_frag`, `alphaieee_frag`, `ospace_frag`: target-specific makefile fragment selection.
  - `RPATH_ENVVAR`, `GCC_SHLIB_SUBDIR`, `BUILD_CONFIG`, `enable_vtable_verify`, `GDB_TK`: build-mode and host-platform feature switches.
  - `hbaseargs`, `bbaseargs`, `tbaseargs`, `host_configargs`, `build_configargs`, `target_configargs`: filtered sub-configure argument forwarding.
  - `FLAGS_FOR_TARGET`: accumulated include/lib/bin search flags for target-side builds, especially for `newlib`, `libgloss`, MinGW, and non-native/cross cases.
  - `PLUGIN_FILE`, `PLUGIN_OPTION`, `AR_PLUGIN_OPTION`, `NM_PLUGIN_OPTION`, `RANLIB_PLUGIN_OPTION`: LTO/plugin support detection for binutils tools.
  - `with_build_time_tools`, `*_FOR_TARGET`: explicit or discovered target tool commands.

- **Dependencies visible here:**
  - Source-tree metadata: `gcc/*/config-lang.in`, `gcc/BASE-VER`, `contrib/compare-debug`, `.gdbinit`, `newlib`, `libgloss`, per-subdir `configure` scripts.
  - External tools/utilities: `sed`, `grep`, `egrep`, `tar`, `install-sh`, `bison`, `m4`, `flex`, `makeinfo`, `expect`, `runtest`, `ar`, `as`, `ld`, `nm`, `ranlib`, `strip`, `objcopy`, `objdump`, `readelf`, `windres`, `windmc`, `dlltool`, `lipo`, `otool`, `dsymutil`, `llvm-config`.
  - Compiler probes depend on `CC`, `CPP`, `CFLAGS`, `CPPFLAGS`, `LDFLAGS`, and on cross/native relationships among `build`, `host`, `target`.

- **Integration role:**
  - Reads each `gcc/*/config-lang.in` fragment to infer language requirements, dependent libraries, stage1 needs, and whether a frontend is supported.
  - Normalizes subdir lists (`configdirs`, `build_configdirs`, `target_configdirs`) before recursive configure happens.
  - Establishes consistent build/host/target tool resolution, preferring prefixed tools, GCC-reported tools, or `--with-build-time-tools`.
  - Precomputes Makefile substitutions (`extrasub_*`, serialization deps) that control recursive configure/build ordering and bootstrap variants.

- **Risks / sharp edges:**
  - This is generated shell; direct edits are brittle and likely belong in `configure.ac`, not here.
  - Language enablement has many silent-disable paths (`unsupported`, missing cargo/GNAT/GDC/libs), so misconfiguration can remove components without obvious failure unless explicitly requested.
  - Cross/Canadian-cross logic is complex; `with_build_time_tools`, `gcc_cv_tool_dirs`, and `FLAGS_FOR_TARGET` interact in nontrivial ways.
  - Plugin detection is heuristic: it probes clang/GCC plugin files and binutils `--plugin` support via test invocations of `ar`.
  - Tool lookup blocks are repetitive and cache-heavy; subtle env changes can be masked by cached `ac_cv_*` values.

- **Study notes:**
  - The most important control flow is: detect prerequisites -> compute enabled languages -> prune subdirs -> synthesize sub-configure args/tool paths.
  - `config-lang.in` is the key extension mechanism: it injects `language`, `target_libs`, `lang_dirs`, `subdir_requires`, `boot_language`, and related dependency metadata.
  - Rust handling is stricter than older frontends here: it checks both C runtime libs and `cargo`, and rejects Canadian-cross cargo usage.
  - Target flag construction is heavily libc/runtime-specific; `newlib` and MinGW cases materially alter include/lib search order.
  - The long repeated `*_FOR_TARGET` lookup blocks are ABI/tooling-relevant: they determine exactly which assembler, linker, archiver, and binary utilities target libraries are built with.
