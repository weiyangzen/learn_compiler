## `sources/binutils-gdb/Makefile.in` (chunk)

This chunk is the generated dependency matrix for the top-level `binutils-gdb` super-build. It does not implement tool logic; it encodes build ordering, optional-vs-required module relationships, bootstrap staging, install sequencing, and regeneration rules for the autogen/autoconf-based build system.

Important symbols and configuration:
- `configure-*`, `all-*`, `install-*`, `check-*`, `info-*`, `dvi-*`, `pdf-*`, `html-*` are the build graph nodes.
- `maybe-*` targets express soft/optional dependencies; plain targets express hard ordering. The comment explicitly documents this distinction.
- `@if gcc-bootstrap` / `@if gcc-no-bootstrap` switch the graph between staged GCC bootstrap mode and single-pass mode.
- Stage variants are pervasive: `stage1`..`stage4`, plus `stageprofile`, `stagetrain`, `stagefeedback`, `stageautoprofile`, `stageautofeedback`. These duplicate configure/build edges per bootstrap phase.
- `stage_last` is used for modules that must wait until the final compiler stage in bootstrap mode.
- `CONFIGURE_GDB_TK`, `GDB_TK`, `INSTALL_GDB_TK` are substituted configure-time knobs controlling Tk-enabled GDB targets.
- Regeneration hooks:
  - `AUTOGEN = autogen` rebuilds `Makefile.in` from `Makefile.tpl` and `Makefile.def`.
  - `AUTOCONF = autoconf` rebuilds `configure` from `configure.ac` and macro files.
  - `config.status` and `Makefile` are regenerated conventionally.
- `.NOEXPORT` and `MAKEOVERRIDES=` prevent command-line variable leakage into submakes.

Dependencies and integration role:
- GCC is a central hub. Its configure/build rules depend on math libs (`gmp`, `mpfr`, `mpc`, `isl`), binutils pieces (`binutils`, `gas`, `ld`, `gold`, `lto-plugin`), support libs (`libiberty`, `libbacktrace`, `libcpp`, `libcody`, `libdecnumber`), and tooling (`build-bison`, `build-flex`, `build-texinfo`, `build-libcpp`, `build-fixincludes`).
- Host-side binary utilities are layered explicitly:
  - `bfd` depends on `libiberty`, optionally `gettext`, `zlib`, `libsframe`.
  - `opcodes` depends on configured/built `bfd` and `libiberty`.
  - `binutils`, `gas`, `ld`, `gold`, `gprof`, `gprofng`, `libctf` each pull from `bfd`, `opcodes`, `libiberty`, parser generators, and localization pieces as needed.
- GDB/GDBserver/GDBsupport integrate with `gnulib`, `readline`, `sim`, `libiconv`, `bfd`, `opcodes`, `libctf`, `libbacktrace`, and optionally Tk.
- Target runtime libraries are sequenced around GCC and each other:
  - In bootstrap mode, many target libs only configure after the corresponding staged GCC build.
  - In no-bootstrap mode, most `configure-target-*` rules depend on `maybe-all-target-libgcc`.
  - `libphobos` additionally depends on target `libbacktrace`, `zlib`, and `libatomic`.
  - `libsanitizer`, `libvtv`, `libffi`, `libitm`, `libgcobol` have explicit ties to `libstdc++-v3`.
  - Many target libraries also wait on `newlib`/`libgloss`, reflecting bare-metal/newlib integration.
- Language/toolchain-specific edges are visible:
  - `libgo` needs target `libffi`, `libbacktrace`, `libatomic`, and in some cases `libstdc++-v3`.
  - `gnattools` needs target `libada`; `gotools` needs target `libgo`.
  - Tcl/Tk/Itcl/Expect/DejaGnu form their own dependency cluster.

Risks:
- This is generated file output; manual edits are likely to be overwritten by `autogen` or `autoconf`.
- The stage explosion makes dependency drift easy: adding a module often requires updating many stage-specific rules consistently.
- The mix of hard and soft edges is subtle; converting a `maybe-*` dependency to a hard dependency can unnecessarily constrain configurations, while weakening a hard dependency can produce late or non-obvious build failures.
- Serialization is partly delegated to `@serialization_dependencies@`; parallel-build behavior depends on configure-time expansion not visible in this chunk.
- Repeated dependency blocks for bootstrap/no-bootstrap and target/newlib cases make omissions hard to spot during maintenance.

Study notes:
- Read this as a declarative DAG, not as procedural make recipes.
- The most important patterns are:
  - staged GCC bootstrap fan-out,
  - host toolchain layering (`libiberty` -> `bfd` -> `opcodes` -> `binutils/gas/ld/gold/gdb`),
  - target runtime libraries hanging off `libgcc` and sometimes `libstdc++-v3`,
  - configure-time regeneration via `autogen`/`autoconf`.
- If tracing why a module builds late or only in some configurations, search for all `configure-<module>`, `all-<module>`, and `install-<module>` variants, including `stage*` forms and `gcc-bootstrap` conditionals.
