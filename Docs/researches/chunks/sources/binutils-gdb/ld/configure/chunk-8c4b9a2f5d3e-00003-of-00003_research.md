## `sources/binutils-gdb/ld/configure`

Partial-view notes for the late `configure` phase of GNU `ld`'s generated Autoconf script.

- **Purpose**
  - Resolves internationalization and charset dependencies (`iconv`, `libintl`, gettext/NLS), optional hashing/compression support (`xxhash`, `zstd`), parser tool availability (`yacc`, `lex`), host capability macros, linker default-policy macros, target emulation lists, and finally emits `config.status`, `libtool`, `Makefile`, and `po/Makefile.in`.
  - This chunk is where generic probe results become concrete build-time defines and link flags for `ld`.

- **Important symbols / configuration**
  - `LIBICONV`, `LTLIBICONV`: assembled link flags for `iconv`, including `-L`, `-l`, and rpath handling.
  - `LIBINTL`, `LTLIBINTL`, `INCINTL`: analogous flags/includes for external `libintl`.
  - `USE_NLS`, `ENABLE_NLS`, `HAVE_GETTEXT`, `HAVE_DCGETTEXT`, `POSUB=po`: govern whether message catalog support is compiled and whether the `po/` subtree participates.
  - `gt_use_preinstalled_gnugettext`, `gt_func_gnugettext_libc`, `gt_func_gnugettext_libintl`: decide whether gettext comes from libc, external `libintl`, or bundled intl sources.
  - `INTL_MACOSX_LIBS`: adds CoreFoundation/CoreServices when macOS locale APIs are available.
  - `WITH_XXHASH`, `HAVE_ZSTD`: optional feature defines; xxhash is compile-tested directly, zstd is found via `pkg-config`.
  - `EMUL`, `all_emuls`, `EMULATION_OFILES`, `EMULATION_LIBPATH`, `TDIRS`: build the set of linker emulation backends from `configure.tgt`, `configure.host`, and `bfd/config.bfd`.
  - `DEFAULT_*` macros such as `DEFAULT_NEW_DTAGS`, `DEFAULT_LD_Z_RELRO`, `DEFAULT_LD_TEXTREL_CHECK`, `DEFAULT_LD_WARN_RWX_SEGMENTS`, `DEFAULT_EMIT_GNU_HASH`: encode policy defaults into `confdefs.h` for the linker binary.
  - `TESTBFDLIB`, `TESTCTFLIB`, `TESTSFRAMELIB`: choose shared-vs-static test link inputs based on `enable_static`.
  - `EXTRA_SHLIB_EXTENSION`: target-vendor/OS-specific extra shared-library suffix (`.sl` for HP, `.a` for LynxOS).

- **Dependencies visible in this chunk**
  - System/framework deps: macOS `CoreFoundation`, `CoreServices`; `dlopen` from libc or `-ldl`; mmap/page-size APIs; standard POSIX headers/functions.
  - I18n deps: `libintl.h`, gettext symbols, `iconv.h`, external `libiconv`.
  - Compression/debug-section deps: in-tree zlib by default, optional system zlib, optional `libzstd >= 1.4.0`.
  - Build tools: `bison`/`byacc`, `flex`/`lex`, `pkg-config`.
  - Internal scripts/config: `${srcdir}/configure.host`, `${srcdir}/configure.tgt`, `${srcdir}/../bfd/config.bfd`, `${srcdir}/emulparams/*.sh`, `po/` catalog files.

- **Integration role**
  - Produces the macro/flag surface that later C sources consume through `config.h`.
  - Determines which linker emulation object files are compiled/linked, so it directly shapes ABI/target coverage of the final `ld`.
  - Controls whether compressed debug section support and external charset/i18n libraries are linked into the executable.
  - Generates `config.status` and `libtool`, so it is also the handoff point from probe logic to reproducible file generation.

- **Risks / fragile points**
  - This is generated shell code with large amounts of duplicated lib-search/rpath logic; manual edits are high-risk unless mirrored back to the Autoconf input.
  - Cross-compiling paths sometimes fall back to guesses (`iconv` behavior, `mmap`), so feature detection can be conservative or inaccurate on non-native builds.
  - `libintl`/`iconv` resolution is order-sensitive; wrong `LDFLAGS`, `CPPFLAGS`, or `.la` dependency propagation can silently change which library instance is used.
  - Target emulation discovery depends on sourced shell fragments (`configure.tgt`, `emulparams/*.sh`); unexpected shell-side variable leakage can affect later targets in the loop.
  - `zstd` detection hard-depends on usable `pkg-config` metadata when `--with-zstd=yes` is requested.
  - The script rewrites `config.status` and even patches `Makefile` command lines at the end; downstream tooling that assumes pristine Autoconf output may be surprised.

- **Study notes**
  - Treat the repeated `LIBINTL`/`LIBICONV` assembly loops as the core library-resolution pattern: search dirs, prefer shared/static depending on policy, add rpaths, then recurse through `.la` dependencies.
  - For NLS behavior, follow this decision chain: `USE_NLS` -> probe gettext in libc -> probe `iconv` -> probe external `libintl` -> maybe add macOS frameworks -> define `ENABLE_NLS`.
  - For target coverage, the key control flow is the `for targ_alias in ...` loop plus sourced `configure.tgt`/`bfd/config.bfd`; that is where enabled emulations and libpaths become build variables.
  - For linker default behavior, the important output is not the shell variables themselves but the emitted `#define DEFAULT_*` lines in `confdefs.h`.
  - Because this is only the final chunk, earlier option parsing and variable initialization are not visible here; interpret these notes as downstream consumption of previously established configure options.
