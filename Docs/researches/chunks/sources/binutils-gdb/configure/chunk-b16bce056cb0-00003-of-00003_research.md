## `sources/binutils-gdb/configure` (partial chunk)

**Purpose**
This chunk is the late-stage, Autoconf-generated target-tool resolution and output-generation logic for the top-level `binutils-gdb` build. It decides which target-side binaries to use, derives plugin flags for LTO/Clang, sets bootstrap/maintainer knobs, and emits `config.status` plus `Makefile` substitution machinery.

**Important symbols / configuration**
- Tool discovery cache variables follow the Autoconf split:
  - `ac_cv_path_*_FOR_TARGET` for absolute-path lookups.
  - `ac_cv_prog_*_FOR_TARGET` for program-name discovery.
  - Final exported tool vars: `RANLIB_FOR_TARGET`, `READELF_FOR_TARGET`, `STRIP_FOR_TARGET`, `WINDRES_FOR_TARGET`, `WINDMC_FOR_TARGET`, and later `AR_FOR_TARGET`, `AS_FOR_TARGET`, `CC_FOR_TARGET`, `CXX_FOR_TARGET`, `LD_FOR_TARGET`, `NM_FOR_TARGET`, etc.
- Discovery precedence is consistent:
  1. Explicit env/user override.
  2. `with_build_time_tools`.
  3. `GCC_FOR_TARGET --print-prog-name=...` when cross-building with GCC available.
  4. `gcc_cv_tool_dirs`.
  5. `PATH` lookup, optionally with `ncn_target_tool_prefix`.
  6. Fallback to synthesized program names like `${ncn_target_tool_prefix}readelf`.
- Build-triple logic:
  - `build != host`: treat tools as preinstalled/Canadian-cross style.
  - `build == host`: prefer freshly built in-tree tools if corresponding dirs are in `configdirs`.
  - `target == host`: can fall back to host tools like `$(AR)`, `$(AS)`, `$(CXX)`.
- In-tree bindings are explicit, e.g.:
  - `$$r/$(HOST_SUBDIR)/binutils/ar`
  - `$$r/$(HOST_SUBDIR)/gas/as-new`
  - `$$r/$(HOST_SUBDIR)/gcc/xgcc -B...`
  - `$$r/$(HOST_SUBDIR)/ld/ld-new`
- C++ handling splits:
  - `CXX_FOR_TARGET`: general target C++ driver.
  - `RAW_CXX_FOR_TARGET`: special libstdc++ path setup.
  - Darwin and non-Darwin use different library/include flag layouts.
- Plugin detection:
  - First probes whether target compiler is Clang via compile test on `__clang__`.
  - If Clang, tries `LLVMgold.so` via compiler `--print-file-name` or `llvm-config --libdir`.
  - Otherwise probes GCC LTO plugins: `liblto_plugin.so`, `liblto_plugin-0.dll`, `cyglto_plugin-0.dll`.
  - Exports `PLUGIN_FILE_FOR_TARGET`, `PLUGIN_OPTION_FOR_TARGET`, and propagates to `AR/NM/RANLIB_PLUGIN_OPTION_FOR_TARGET`.
- Build-mode flags:
  - `USE_MAINTAINER_MODE`
  - `stage1_cflags`
  - `stage1_checking`
  - `stage2_werror_flag`
  - `compare_exclusions`

**Dependencies**
- Generated Autoconf helpers: `as_fn_executable_p`, `ac_fn_c_try_compile`, `as_fn_append`, `as_fn_mkdir_p`, `as_fn_error`.
- External tools: `sed`, `awk`, `sort`, `diff`, `dirname`, `expr`, `mktemp`, `mv`, shell builtins.
- Toolchain executables and metadata: `gcc`, `clang`, `llvm-config`, target binutils tools, in-tree GCC/binutils/ld outputs.
- Source-tree markers:
  - `${srcdir}/gcc/DEV-PHASE`
  - `libstdc++-v3/scripts/testsuite_flags`

**Integration role**
- This is central build orchestration glue, not product logic.
- It binds top-level configure decisions to subproject outputs (`binutils`, `gas`, `gcc`, `ld`, `libstdc++-v3`) and ensures later Makefile rules invoke the correct target-aware binaries.
- The `config.status` generation block is the standard Autoconf file-instantiation engine, ending with `Makefile` creation and postprocessing through `extrasub_build`, `extrasub_host`, and `extrasub_target`.

**Risks**
- The repeated probe pattern is highly duplicated; behavior changes are easy to make inconsistently across tools.
- Cross/Canadian-cross branching is subtle; incorrect `build/host/target` assumptions can silently select host tools instead of target tools.
- Plugin detection is best-effort and filename-based; nonstandard packaging/layouts may disable LTO plugin usage without a hard failure.
- The visible host-tool fallback for `GCC_FOR_TARGET` is suspicious: it assigns `GCC_FOR_TARGET='$()'`, unlike adjacent `$(AR)`/`$(CXX)` style assignments. If this is not a prompt artifact, it looks like a real generated-configure defect worth tracing back to `configure.ac`.
- `config.status` generation relies on portable-shell workarounds; edits here are brittle and should generally be made in `configure.ac`, not directly in generated `configure`.

**Study notes**
- Read this as generated code with a template pattern: “path cache -> program cache -> synthesized default -> classify as just compiled / host tool / pre-installed.”
- The most meaningful logic is not the shell scaffolding but:
  - precedence of tool resolution,
  - when in-tree tools override system tools,
  - how compiler/plugin discovery affects binutils invocation,
  - bootstrap defaults derived from `DEV-PHASE`, `BUILD_CONFIG`, and `enable_languages`.
- If researching behavior, map each `_FOR_TARGET` variable to where Makefiles later consume it; this chunk only establishes the values.
