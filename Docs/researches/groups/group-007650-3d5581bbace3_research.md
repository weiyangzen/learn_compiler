## `sources/systemtap/elaborate.h`
Purpose: central semantic/elaboration interface for SystemTap AST processing: symbol resolution (`symresolution_info`), type resolution (`typeresolution_info`), probe derivation (`derived_probe`, `derived_probe_group`, `derived_probe_builder`), alias expansion, probewrite evaluation, and constant folding. Important symbols are the visitor-based passes, `match_node`/`match_key` probe-point matcher tree, and fixpoint helpers `update_visitor_loop` / `var_expand_const_fold_loop`; dependencies are the AST/session types from `staptree.h`, `parse.h`, `session.h`, ELF/DWARF via `libdw`, and privilege handling. Integration role: this header defines the pass pipeline contract used between parsing and translation/unparsing. Risks/study notes: many routines are intentionally non-throwing during ordinary type failures, so error reporting is side-effectful through `session.print_error()`; alias recursion and probe duplication/unprivileged stamping are explicit concerns.

## `sources/systemtap/git_version.sh`
Purpose: generate a C header fragment describing git/build provenance, optionally as a full example program. Key configuration is CLI parsing for `--output`, `--srcdir`, `--keep-if-no-repo`, `--example`, plus emitted macros such as `GIT_REPO`, `GIT_SHAID`, `GIT_BRANCH`, `GIT_DIRTY`, `GIT_MESSAGE`. Dependencies are POSIX shell tools, `git`, `sed`, `tr`, `wc`, `cmp`, and `mv`; it integrates into autotools-style builds by producing stable generated output and avoiding rewrites when unchanged. Risks/study notes: remote URL credential stripping relies on a simple regex, dirty detection uses old-git-compatible commands, and the script intentionally supports dist-tarball/non-repo builds.

## `sources/systemtap/hash.cxx`
Purpose: compute stable cache keys for compiled scripts and helper artifacts (`stapconf`, tracequery, typequery, uprobes) from toolchain, runtime, kernel, and script inputs. Important symbols are `stap_hash`, `get_base_hash`, `create_hashdir`, and the exported `find_*_hash` functions; dependencies include `session.h`, `staputil.h`, `mdfour.h`, filesystem metadata (`stat`), and environment variable `SYSTEMTAP_NLEVELS`. Integration role: it drives cache path/module naming (`s.module_name`, `s.hash_path`, `s.translated_source`) and writes per-hash audit logs. Risks/study notes: hashing uses MD4-style code for cache identity, not security; `add(const unsigned char*)` logs pointer values rather than buffer contents to `parm_stream`, and cache invalidation is intentionally sensitive to compiler/runtime/kernel mtimes and custom flags.

## `sources/systemtap/hash.h`
Purpose: public declarations for hash/cache path computation used by the session pipeline. Important items are `MODULE_NAME_LEN` and the `find_script_hash`, `find_stapconf_hash`, `find_tracequery_hash`, `find_typequery_hash`, and `find_uprobes_hash` APIs; it depends on `systemtap_session` being visible from includers. Integration role is small but important: callers use it to derive module names and cache filenames consistent with kernel module length limits.

## `sources/systemtap/includes/stap-probe.h`
Purpose: thin wrapper exposing `PROBE`, `PROBE1`...`PROBE10` macros that either expand to SystemTap SDT probes or disappear at compile time. Key configuration is `ENABLE_SDT_PROBES`; dependency is `config.h` plus `sys/sdt.h`. Integration role: lets project code instrument itself without directly depending on the larger macro API. Risk: when SDT probes are disabled these become empty statements, so code must not rely on side effects in macro arguments.

## `sources/systemtap/includes/sys/sdt-config.h.in`
Purpose: autoconf template for assembler capability flags consumed by SDT macro generation. Important defines are `_SDT_ASM_SECTION_AUTOGROUP_SUPPORT` and `_SDT_ASM_SECTION_RETAIN_SUPPORT`, substituted from configure-time checks. Integration role: gates how `sys/sdt.h` emits COMDAT/retain-capable sections for note metadata. Study note: this is purely build-time configuration, but ABI-relevant because section flags affect link behavior.

## `sources/systemtap/includes/sys/sdt.h`
Purpose: full static probe definition API for C, C++, and assembler, emitting a nop plus `.note.stapsdt` metadata describing probe arguments for consumers like SystemTap/gdb. Important symbols are `_SDT_PROBE`, `STAP_PROBE{,1..12}`, variadic `STAP_PROBEV`, `STAP_PROBE_ASM`, DTrace aliases, and the operand/type-sign encoding machinery (`_SDT_ARG`, `_SDT_ARGFMT`, `_SDT_ASM_BODY`, `_SDT_ASM_BASE`); dependencies include compiler builtins, architecture-specific operand templates, `sdt-config.h`, and optional semaphore support. Integration role: this is ABI/binary-tooling critical, because it defines emitted note format, section layout, argument encoding, and compatibility behavior across compilers/architectures. Risks/study notes: heavy macro metaprogramming makes compiler/version portability a concern; operand-width mismatches are explicitly documented, and C++ signedness/type classification is handled via template specializations.

## `sources/systemtap/initscript/99stap/check.in`
Purpose: dracut module `check` helper deciding whether the SystemTap initramfs module should be included. It sources `params.conf`, requires `ONBOOT_SCRIPTS` to be non-empty, and otherwise returns `255` so the module is only added when explicitly requested. Integration role: prevents accidental inclusion during generic initramfs rebuilds.

## `sources/systemtap/initscript/99stap/install.in`
Purpose: dracut install helper that stages `staprun`, `stapio`, compiled `.ko` scripts, copied params, and the boot hook into the initramfs. Dependencies are dracut helper functions (`dracut_install`, `inst`, `inst_simple`, `inst_hook`) and variables sourced from `params.conf`. Risk/study note: it assumes cached kernel modules named in `ONBOOT_SCRIPTS` already exist under `CACHE_PATH`.

## `sources/systemtap/initscript/99stap/module-setup.sh.in`
Purpose: combined dracut module definition with `check`, `depends`, and `install` functions; functionally overlaps `check.in` and `install.in`. Key behavior is the same explicit-opt-in gate and payload installation path. Integration role: dracut can consume this standard module entrypoint directly. Study note: duplication means behavior drift is a maintenance risk.

## `sources/systemtap/initscript/99stap/start-staprun.sh`
Purpose: initramfs-time launcher that loads configured SystemTap kernel modules through `staprun`. It reads `/etc/systemtap-params.conf`, writes temporary logs/PID-related files under `/run/systemtap`, expands per-script options via `eval`, and optionally redirects stderr per `LOG_BOOT_ERR`. Risks: unquoted variable expansions and `eval` mean config values must be trusted and shell-safe.

## `sources/systemtap/initscript/config.stap-server.in`
Purpose: commented template for global stap-server service configuration. Important variables are `CONFIG_PATH`, `STAT_PATH`, `LOG_FILE`, and `STAP_USER`; integration role is as an overridable shell fragment read by service tooling. Study note: no executable logic, but the paths define runtime layout.

## `sources/systemtap/initscript/config.systemtap.in`
Purpose: commented template for the `systemtap` service configuration. Important variables include script/cache/state/log paths and behavioral switches like `PASSALL`, `RECURSIVE`, `AUTOCOMPILE`, `DEFAULT_START`, and `LOG_BOOT_ERR`. Integration role: these directly feed `systemtap.in` service behavior.

## `sources/systemtap/initscript/stap-server.in`
Purpose: very small init script shim for the compile server. It sets `STAP_USER=stap-server` and execs the installed `stap-server` program with the original arguments. Integration role: delegates all real logic to the main script, keeping distro/service integration thin.

## `sources/systemtap/initscript/systemtap.in`
Purpose: full SysV-style service manager for compiling, starting, stopping, status-checking, cleaning, and embedding SystemTap scripts into initramfs. Important symbols/configuration are the config file loading, script discovery/validation, dependency sorting (`sort_dependency`), cache validation/compilation (`check_cache`, `compile_script`), runtime option normalization (`get_run_opts`), dracut integration (`update_dracut`, `onboot`), and PID/module status management; dependencies are `stap`, `staprun`, `uname`, `lsmod`, `dracut`, shell utilities, and `/proc/systemtap`. Integration role: this is the operational orchestration layer between `.stp` scripts, cached `.ko` modules, background execution, and boot-time packaging. Risks/study notes: widespread unquoted expansions, `eval`, and `getopt` parsing make option safety subtle; module-running detection relies on `lsmod`/pidfiles, and cache freshness is based on file mtimes plus saved `uname -a` and option strings.

## `sources/systemtap/interactive-notebook/Makefile.am`
Purpose: automake install rules for the Jupyter/interactive-notebook subtree. Important behavior is installing launcher scripts into `bindir`, copying notebooks/docs/kernel assets/tests into `$(pkgdatadir)/interactive-notebook`, and generating `isystemtap/constants.py` from `VERSION`, `pkgdatadir`, and `prefix`. Integration role: packages both runtime Python assets and the JupyterLab extension bundle. Risk/study note: brace globs in shell loops assume shell support during install commands.

## `sources/systemtap/interactive-notebook/Makefile.in`
Purpose: generated automake output corresponding to `Makefile.am`. The substantive project-specific logic is the same install/clean/uninstall behavior; the rest is autotools scaffolding and configure substitution. Integration role: build consumers use this directly, so substituted variables like `VERSION`, `prefix`, and install paths become concrete packaging inputs.

## `sources/systemtap/interactive-notebook/codemirror/jupyterlab-stap-highlighting/__init__.py`
Purpose: JupyterLab extension discovery hook for the syntax-highlighting package. Its single exported function returns the extension name and `static` source directory mapping. Integration role: enables JupyterLab to locate and load the frontend bundle.

## `sources/systemtap/interactive-notebook/codemirror/lib/plugin.js`
Purpose: frontend JupyterLab plugin that registers `.stp` files and forces notebook code cells into SystemTap or Python mode based on the first-line magic. Important symbols are `registerStapFileType`, `highlightStapCell`, and the `autoStart` plugin requiring `INotebookTracker`; dependencies are JupyterLab notebook/cell APIs and the local `stap` CodeMirror mode. Integration role: keeps notebook editors usable for mixed `%%python` / SystemTap workflows. Risks/study notes: mode detection only inspects line 0, and it mutates CodeMirror options on tracker events rather than through a model abstraction.

## `sources/systemtap/interactive-notebook/codemirror/lib/stap.js`
Purpose: CodeMirror simple-mode lexer for SystemTap syntax highlighting. Important rules cover comments, embedded C `%{...%}`, numeric/string literals, keywords, macros/at-words, variables, operators, and editor metadata (`closeBrackets`, fold, indentation); dependencies are CodeMirror core and `addon/mode/simple`. Integration role: provides both notebook-cell and file editor language mode registration under `text/x-systemtap` / `text/systemtap`. Risks/study notes: the grammar is regex-based and intentionally approximate, so nested/edge-case language constructs can be mis-highlighted.

## `sources/systemtap/interactive-notebook/codemirror/package.json`
Purpose: package manifest for the JupyterLab highlighting extension. Important configuration is package identity, `main: lib/plugin.js`, `jupyterlab.extension: true`, GPLv2+ license, and dependencies on `@jupyterlab/codemirror` plus `ls`. Integration role: drives npm install/build/link workflows used by `stap-jupyter-install`. Study note: dependency pinning is very loose (`*`), so frontend compatibility may vary by JupyterLab version.

## `sources/systemtap/interactive-notebook/container/runtime_container_config.sh`
Purpose: post-install runtime configurator for the notebook container, rewriting `isystemtap/constants.py` and LSP config to target the host SystemTap via SSH. Important behavior is discovering the installed Python package path, setting `SSH_DEST='127.0.0.1'`, deriving an absolute `stap` path from `STAP_PREFIX`, and editing `jupyter_stap_lsp.json` with `jq`. Risks/study notes: it rewrites installed package files in place, assumes `jq` and `jupyter --config` layout, and shells around quoted values somewhat loosely.

## `sources/systemtap/interactive-notebook/isystemtap/__init__.py`
Purpose: package marker for the SystemTap Jupyter kernel. Its only substantive symbol is `__version__ = '1.0.0'`. Integration role: minimal packaging metadata.

## `sources/systemtap/interactive-notebook/isystemtap/__main__.py`
Purpose: module entrypoint for `python -m isystemtap`. It imports `SystemtapKernel` and runs `run_as_main()`, bridging the package to Jupyter kernel launch semantics. Integration role: referenced by `kernel.json`.

## `sources/systemtap/interactive-notebook/isystemtap/kernel.json`
Purpose: Jupyter kernelspec describing how to start the kernel. Important fields are `argv: ["python", "-m", "isystemtap", "-f", "{connection_file}"]`, language `systemtap`, and display name `ISystemtap`. Integration role: this is the registration artifact installed by `stap-jupyter-install`.

## `sources/systemtap/interactive-notebook/isystemtap/poll.py`
Purpose: fork of `jupyter-ui-poll` adapted for a non-IPython interactive model, allowing long-running notebook work to keep processing kernel/UI events. Important symbols are `KernelWrapper`, `ui_events`, `with_ui_events`, iterator wrappers, and `run_ui_poll_loop`; dependencies include `asyncio`, `IPython.get_ipython`, `zmq`, `tornado`, and `jupyter_ui_poll._async_thread`. Integration role: `stap_jobjects.py` uses it to keep widget controls responsive while `stap` subprocesses run. Risks/study notes: it monkey-patches kernel `execute_request` handlers and relies on ipykernel internals, so version sensitivity is high.

## `sources/systemtap/interactive-notebook/isystemtap/stap_jobjects.py`
Purpose: main execution/model layer for notebook cells, namespaces, subprocess I/O streaming, histograms, widget dashboards, example browsing, probe listing, and Python/SystemTap mixed execution. Important symbols are `format_subprocess_args`, `JSubprocess`, `JHistogram`, `JNamespace`, `JCell`, `CellExeMode`, plus `JCell` methods for parsing magics, validation (`stap -p1/-p2`), running monitor-mode scripts, histogram rewriting via `JUPYTER_MAGIC`, example DB queries, and probe lookup; dependencies are extensive: `subprocess`, threads/queues, `json5`, `sqlite3`, `bqplot`, `ipywidgets`, `ipyevents`, `IPython.display`, and the local `poll` module. Integration role: this is the notebook’s core UX and execution engine, translating cells into `stap`/`staprun` behavior and reflecting `/proc/systemtap/<module>/monitor_status` into widgets. Risks/study notes: strong reliance on shelling out, `/proc/systemtap` control files, regex/magic parsing, and `eval`-like namespace behavior makes correctness/versioning subtle; there are explicit FIXME comments around polling, histograms, extension behavior, and upstreaming local patches.

## `sources/systemtap/interactive-notebook/isystemtap/stap_kernel.py`
Purpose: ipykernel-based kernel implementation exposing SystemTap as a Jupyter language kernel. Important symbols are `SystemtapKernel`, `do_execute`, `do_complete`, `do_shutdown`, rich-output helpers (`display`, `print`, `write`, `error`), `_formatter`, and `format_message`; dependencies are `ipykernel`, `ipywidgets` comm plumbing, logging, and `stap_jobjects`. Integration role: it is the control-plane entrypoint that turns cell execution requests into `JCell.execute()` calls and manages widget communications. Risks/study notes: it asserts `ipykernel > 6.12` because it depends on cell IDs, mutates `sys.stdout.write`, and its completion support is intentionally shallow outside magic/namespace handling.

## `sources/systemtap/interactive-notebook/jupyter_stap_lsp.json`
Purpose: Jupyter server language-server registration for SystemTap. Important configuration is the `stap-language` entry with `argv`/`debug_argv`, `languages`, `mime_types`, and display name. Integration role: enables editor/LSP features when the local or container-adjusted `stap --language-server` is available.

## `sources/systemtap/interactive-notebook/setup.py`
Purpose: minimal Python packaging script for `isystemtap`. Important metadata is package name/version/URL and `packages=['isystemtap']`; dependency is `distutils.core`. Integration role: `stap-jupyter-install` copies this into a user-local directory and installs the kernel package from there. Study note: this is intentionally minimal and omits dependency specification.

## `sources/systemtap/interactive-notebook/stap-jupyter-container.in`
Purpose: launcher/build/publish/remove wrapper for an `isystemtap` podman container. Important configuration is mode parsing (`--run`, `--pull`, `--build`, `--publish`, `--remove`), image repo/tag/key options, host SSH key staging for container-to-host `ssh 127.0.0.1`, runtime env extraction from generated `constants.py`, and conditional UID/GID mappings for rootless runs; dependencies are `podman`, `ssh`, `awk`, `grep`, `mktemp`, and installed notebook assets. Integration role: it provides the containerized notebook workflow while still executing host `stap`. Risks/study notes: it touches `authorized_keys`, mounts host `/proc`, uses `--privileged --net=host`, and has some variable inconsistencies (`podman login $REPO` vs parsed repo option), so security/robustness deserves scrutiny.

## `sources/systemtap/interactive-notebook/stap-jupyter-install.in`
Purpose: installer/remover for the kernel package, lab extension, and LSP config. Important behavior is dependency installation via `mamba` or `pip`, kernelspec installation, local copy/install of `isystemtap`, optional npm-based labextension link, and conditional LSP config installation or container-mode setup; dependencies are `python`, `pip`, `jupyter`, optionally `mamba`, `npm`, and `stap --help` output. Integration role: this is the user-facing setup path for notebook functionality. Risks/study notes: it installs into per-user directories, mixes Python packaging/tooling models, and assumes certain Jupyter CLI/layout conventions.

## `sources/systemtap/interactive-notebook/tests/stap_test_kernel.py`
Purpose: integration-style test suite for the `isystemtap` kernel, especially around explicit `cellId` metadata that generic helpers do not cover. Important symbols are `ISystemtapKernelTests`, custom `execute_helper`, and tests for basic script execution, namespace stitching, command-line args, cell replacement semantics, histogram rendering, Python cells, error paths, and `!` shell execution; dependencies are `jupyter_client`, `jupyter_kernel_test`, `unittest`, and a working installed kernel. Integration role: validates end-to-end notebook behavior against actual kernel I/O messages rather than unit-level internals. Risks/study notes: tests are timing- and environment-sensitive, with visible FIXME comments around monitor startup lag and cell-lifetime behavior.
