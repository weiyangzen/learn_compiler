## `sources/binutils-gdb/gold/configure`

Partial-view notes for chunk `chunk-a211efabbdee-00001-of-00002` only.

**Purpose**
This is the generated Autoconf `configure` script for the `gold` linker (`PACKAGE_NAME='gold'`, `PACKAGE_VERSION='0.1'`). Its role is to probe the host/build/target environment, resolve toolchain and library capabilities, and emit configuration state into `config.log`, `confdefs.h`, and later `config.status`/Makefiles. In this chunk it covers bootstrap shell portability, option parsing, core compiler/tool discovery, target selection, plugin/NLS/sysroot configuration, and a large amount of portability probing.

**Important symbols and configuration**
- Package identity and source anchor:
  - `PACKAGE_*` variables define package metadata.
  - `ac_unique_file="gold.cc"` is used to verify `srcdir`.
- Generated shell helpers:
  - `as_fn_error`, `as_fn_exit`, `as_fn_mkdir_p`, `as_fn_append`, `as_fn_arith`, plus many `ac_fn_*` compile/link/header test helpers.
  - These are Autoconf runtime primitives; they centralize error handling and feature probes.
- Core substitution/config variables:
  - `ac_subst_vars` is large and includes linker feature toggles, target flags, compiler tools, NLS, zstd/jansson/pkg-config knobs, etc.
  - `ac_user_opts` exposes user-facing switches such as `--enable-gold`, `--enable-plugins`, `--enable-relro`, `--enable-targets`, `--with-sysroot`, `--with-lib-path`, `--with-system-zlib`, `--with-zstd`, `--enable-jansson`, `--enable-threads`.
- Build/host/target canonicalization:
  - Uses `config.guess` and `config.sub`.
  - Populates `build_*`, `host_*`, `target_*`, `cross_compiling`, and `ac_tool_prefix`.
- Output config macros emitted in this chunk:
  - `TARGET_SYSTEM_ROOT`, `TARGET_SYSTEM_ROOT_RELOCATABLE`
  - `DEFAULT_LD_Z_RELRO`
  - `DEFAULT_HASH_STYLE`
  - `GOLD_DEFAULT_MACHINE`, `GOLD_DEFAULT_SIZE`, `GOLD_DEFAULT_BIG_ENDIAN`, `GOLD_DEFAULT_OSABI`
  - `LIB_PATH`
  - feature macros such as `ENABLE_PLUGINS`, `NATIVE_LINKER`, `HAVE_ICONV`, `ENABLE_NLS`, header availability macros, endian/word-size target presence macros.
- Default target conditionals:
  - Automake conditionals like `DEFAULT_TARGET_AARCH64_TRUE/FALSE`, `DEFAULT_TARGET_X86_64_TRUE/FALSE`, etc. are set from `targ_obj` after sourcing `configure.tgt`.

**Dependencies visible in the chunk**
- Build helpers/scripts:
  - `install-sh`/`install.sh`/`shtool`
  - `config.guess`, `config.sub`, `config.rpath`, `depcomp`, `missing`, `mkinstalldirs`
  - `configure.tgt` is sourced for per-target metadata.
- Required/optional toolchain tools:
  - `CC`, `CXX`, `CPP`, `YACC`, `RANLIB`, `NM`, `STRIP`, `AWK`, `GREP`, `EGREP`, `ld`
  - automake/autoconf tools: `aclocal`, `autoconf`, `automake`, `autoheader`, `makeinfo`
- Optional libraries/features detected here:
  - `dlopen`/`dlsym` via `dlfcn.h` and optionally `-ldl` for plugin support
  - `iconv` / `libiconv`
  - `gettext` / `libintl`
  - macOS CoreFoundation/CoreServices for locale/NLS integration
- Platform headers and feature macros:
  - Standard C headers plus `windows.h`, `dlfcn.h`, `minix/config.h`.

**Integration role**
- This script is the top-level configuration gate for `gold` before compilation. It determines:
  - which linker targets are built (`TARGETOBJS`, `ALL_TARGETOBJS`, default target conditionals),
  - whether the produced linker is treated as native/cross,
  - default runtime behavior compiled into `gold` such as sysroot, default library path, RELRO default, and default ELF hash style,
  - whether optional facilities such as plugins and NLS are compiled in.
- The `configure.tgt` sourcing is especially important: it translates canonical targets into implementation object files and ABI properties. This is the bridge from triplets to actual `gold` backend objects.
- The extensive compiler/linker probes also feed Automake dependency generation and portability wrappers, affecting how the rest of the tree is built rather than `gold` logic alone.

**Risks and portability concerns**
- This file is generated, not handwritten. Manual edits are fragile and likely to be overwritten by regenerating from `configure.ac`/Automake inputs.
- The script embeds many cached probe results and environment-sensitive checks; stale cache or changed environment variables can invalidate builds, which is why it explicitly errors on precious-variable drift.
- Plugin support is host-capability dependent: `--enable-plugins` hard-fails if no `dlopen`-style support is detected.
- Default behaviors are compiled in from configure-time policy:
  - RELRO defaults to enabled unless overridden.
  - Hash style defaults vary by target and exclude GNU hash on MIPS by default.
  - `LIB_PATH` and `TARGET_SYSTEM_ROOT` can materially alter linker search behavior.
- Target expansion depends on sourced `configure.tgt`; unsupported or miscanonicalized targets fail early.
- There is repeated Autoconf/Automake probe code in this chunk, which is normal for generated scripts but makes auditing harder and increases the chance of overlooking effective settings.
- NLS/libiconv/libintl detection is complex and platform-sensitive, especially around rpath injection and external library selection.

**Study notes**
- Read this as generated build logic, not project business logic. The high-signal parts for `gold` behavior are:
  - option declarations in `ac_user_opts`,
  - emitted `#define`s in `confdefs.h`,
  - target selection loop over `$target $canon_targets`,
  - plugin gating,
  - sysroot / `LIB_PATH` / default hash style / RELRO policy.
- `configure.tgt` is the key follow-up file for understanding backend selection; this chunk only shows how its outputs are consumed.
- For ABI/binary-tooling relevance, the most important outputs in this chunk are:
  - `TARGET_SYSTEM_ROOT`
  - `LIB_PATH`
  - `DEFAULT_HASH_STYLE`
  - `DEFAULT_LD_Z_RELRO`
  - `GOLD_DEFAULT_*`
  - `TARGETOBJS`
- This chunk ends mid-NLS/gettext handling, so final substitutions/output generation are not visible here.
