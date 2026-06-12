# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/configure.ac

## Purpose

This file is the authoritative Autoconf input for the `stdcompat` bundle. It defines how the package identifies the OCaml toolchain, derives version and platform capability information, selects compatibility-generation modes, and enumerates every file that `configure`/`config.status` must instantiate. Its main purpose is not to compile code directly but to parameterize a large matrix of generated OCaml interfaces and implementations so the library can adapt to many OCaml releases.

## Important APIs and Data Structures

- `AC_INIT`, `AM_INIT_AUTOMAKE`, and `AM_MAINTAINER_MODE` establish package metadata and Automake integration.
- `AC_DEFUN` introduces reusable local macros:
  - `AC_OCAMLFIND_PKG` checks whether an `ocamlfind` package exists and can compile a minimal module reference, then exports a substitution variable.
  - `AC_DISABLE_BLOCK`, `AC_ENABLE_BLOCK`, `AC_WITH_BLOCK`, `AC_WITHOUT_BLOCK`, and `AC_WITH_BLOCK_PKG` define a block-comment substitution scheme for toggling OCaml and C code sections in templates.
  - `AC_WITH_OCAML_VERSION` derives `FROM_*` and `BEFORE_*` block toggles from lexical version comparisons.
- Toolchain state is stored in substituted variables such as `OCAML`, `OCAMLC`, `OCAMLOPT`, `OCAMLDOC`, `OCAMLDEP`, `OCAMLMKLIB`, `OCAMLBEST`, `CMAX`, `OBJEXT`, `target_os_type`, `OCAML_FLAMBDA2`, and the parsed version fragments.
- Automake conditionals such as `OCAML_SUPPORTS_BYTECODE`, `OCAML_SUPPORTS_NATIVE`, `OCAML_SUPPORTS_SHARED`, `OCAML_SUPPORTS_NO_ALIAS_DEPS`, `OCAML_SUPPORTS_BIN_ANNOT`, and `OCAML_SUPPORTS_ALERT` encode build capability decisions for `Makefile` consumption.
- The `AC_CONFIG_FILES` list is the central integration manifest. It enumerates build metadata plus a large set of generated `.ml` and `.mli` compatibility files, many of which are instantiated from `.in` templates using the version and feature substitutions computed above.

## Control Flow

1. Package initialization reads the package version from `VERSION` via `m4_esyscmd`, enabling configure-time metadata to stay synchronized with the source tree.
2. The script defines helper macros first so later probes can express feature gating compactly.
3. It locates `ocaml` and `ocamlc`, then extracts `OCAMLVERSION` from compiler verbose output and decomposes that string into major, minor, patchlevel, and release-extra fields.
4. Release metadata is normalized into substitutions that distinguish stable releases, `+trunk`-style versions, and `~` development versions.
5. Toolchain selection then branches on `ocamlfind` availability. If present, tool invocations are rewritten through `ocamlfind`; otherwise the script locates raw binaries for native compilation, documentation, dependency generation, and library building.
6. The configuration chooses `OCAMLBEST` and `CMAX` based on whether native compilation is available, aborting if no compiler or no `ocamldep` exists.
7. It queries object extension, target OS type, and `flambda2` support using version-sensitive probing logic because older OCaml versions expose different configuration interfaces.
8. The `--enable-magic` option is resolved, then a long sequence of `AC_WITH_OCAML_VERSION` calls establishes per-version block toggles from OCaml 3.07 through 5.3.0.
9. Platform toggles for `WIN32`, `CYGWIN`, `UNIX`, and `FLAMBDA2` are derived, followed by Automake conditionals for broader build features such as shared libraries and alerts.
10. `INCLUDE_DEPEND` is substituted with Makefile fragment text, `AC_CONFIG_FILES` enumerates all outputs, and `AC_OUTPUT` emits `configure`/`config.status` behavior. Final notices summarize detected version and magic-mode policy.

## Dependencies

- Depends on GNU Autoconf and Automake macro processing to produce `configure` and later `Makefile` behavior.
- Uses standard shell utilities at configure time: `tr`, `sed`, `cut`, `sort`, `head`, `grep`, and `echo`.
- Requires a local `VERSION` file at Autoconf generation time because `m4_esyscmd([tr -d '\n' <VERSION])` embeds that value into package metadata.
- Depends on the OCaml toolchain and optionally `ocamlfind`; several probes compile or query real tools rather than just checking paths.
- Relies on numerous `.in` template files and concrete output file targets listed in `AC_CONFIG_FILES`.

## Integration Points

- This file is the source of truth for the generated [configure](/home/sansha-2/Github/learn_compiler/sources/coccinelle/bundles/stdcompat/stdcompat-current/configure) script and therefore the correct maintenance point for build-configuration changes.
- The version/block substitution macros integrate directly with source templates such as `stdcompat__init.mli.in` and the many `*_s.mli.in` / `*_s.ml` generation rules, controlling which compatibility definitions are commented in or out for a given OCaml release.
- Automake consumes the declared conditionals and substitutions to decide support for bytecode, native code, shared libraries, dependency inclusion, and other build features.
- The optional `AC_OCAMLFIND_PKG` macro provides a pattern for package-sensitive feature integration, even though this file’s mainline flow in the visible excerpt centers on core toolchain detection rather than third-party package activation.

## Risks

- Version comparison is implemented with `printf ... | sort | head -n1`, which is pragmatic but fragile if OCaml version formats deviate from the assumed lexical ordering rules.
- Patchlevel parsing takes fixed character slices from the third version component; multi-digit patchlevels or unexpected suffix structures could be interpreted incorrectly.
- The file encodes a long, explicit OCaml-version matrix up through 5.3.0. New compiler releases require manual extension or template logic may silently stop modeling newer APIs precisely.
- Tool detection behavior differs depending on whether `ocamlfind` exists, so two systems with the same compiler but different packaging may receive different command substitutions and failure modes.
- `AC_CONFIG_FILES` is extensive and tightly coupled to the source tree. Renaming or removing templates without updating this manifest will break configure or produce incomplete generated sources.

## Test and Build Signals

- `AC_MSG_CHECKING`, `AC_MSG_RESULT`, and `AC_MSG_NOTICE` provide structured configure-time telemetry for OCaml version, best compiler choice, target OS type, `flambda2`, and magic-mode selection.
- `AC_MSG_ERROR` gates the build on two essential prerequisites: an available OCaml compiler and `ocamldep`.
- `AM_CONDITIONAL` declarations expose capability signals to the generated `Makefile`, making support for bytecode, native code, shared libraries, bin-annot, alerts, and no-alias-deps visible in build behavior.
- The presence of `AC_CONFIG_FILES([META Makefile])` plus the long list of generated modules indicates the build pipeline is generation-heavy; successful configuration should be validated by the creation of those outputs via `config.status`.
- The final post-`AC_OUTPUT` notices act as a concise acceptance signal that the configure logic completed and selected the intended compatibility mode.
