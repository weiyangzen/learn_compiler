## `sources/bpf-next/tools/testing/ktest/examples/include/bisect.conf`
- Purpose: example `ktest.pl` include for two bisect workflows, ordinary `git bisect` and config-level bisect.
- Important settings: `RUN_TEST := ${SSH} hackbench 50`; `TEST_TYPE = bisect` with `BISECT_GOOD`, `BISECT_BAD`, `CHECKOUT`, `BISECT_TYPE`, `BISECT_CHECK`, `MIN_CONFIG`; alternate `TEST_TYPE = config_bisect` with `CONFIG_BISECT_TYPE`, `CONFIG_BISECT`, `CONFIG_BISECT_GOOD`.
- Dependencies/integration: relies on `defaults.conf` for `SSH`, `THIS_DIR`, and on `ktest.pl` features such as `TEST_START IF`, config-variable `:=`, and bisect-specific options parsed by `%option_map`.
- Risks: examples assume a bootable `config-bisect`, valid git refs, and a remote `hackbench`; config-bisect comments explicitly note a known limitation that “bad” config must be a superset of “good”.
- Study notes: good reference for how the DSL separates temporary config variables (`RUN_TEST :=`) from persistent runtime options (`TEST = ${RUN_TEST}`).

## `sources/bpf-next/tools/testing/ktest/examples/include/bootconfig.conf`
- Purpose: reusable bootconfig test definitions that inject a bootconfig script into an initrd, boot, then verify behavior on the target.
- Important settings: `INITRD`, `BOOTCONFIG`, `BUILD_TYPE := oldconfig`, helper macros `ADD_BOOTCONFIG`, `BOOTCONFIG_TEST_PREP`, `CLEAR_BOOTCONFIG`, `DO_TEST`; three `TEST_START` cases for `boottrace`, `functiongraph`, and `tracing`.
- Dependencies/integration: depends on `SSH`, `SSH_USER`, `MACHINE`, `BOOTCONFIG_PATH`, and remote `scp`/`bootconfig`; each test uses `PRE_TEST`, `PRE_TEST_DIE = 1`, `POST_TEST`, and appends `config-bootconfig` via `ADD_CONFIG`.
- Risks: `BUILD_TYPE = nobuild` means the flow assumes the target kernel/initrd already matches the bootconfig being tested; cleanup is remote and stateful, so failed `POST_TEST` can leave modified initrd state behind.
- Study notes: this file shows how `ktest` uses shell fragments as first-class orchestration steps around the main build/boot/test loop.

## `sources/bpf-next/tools/testing/ktest/examples/include/defaults.conf`
- Purpose: shared baseline for example machine configs; centralizes paths, SSH access, reboot policy, and x86-oriented kernel build defaults.
- Important settings: `THIS_DIR`, `CONFIG_DIR`, `SSH_USER`, `SSH`, `BUILD_DIR`, `OUTPUT_DIR`, `BUILD_TARGET`, `TARGET_IMAGE`, `SCRIPTS_DIR`, `POWER_CYCLE`, `POWER_OFF`, `LOCALVERSION`, `GRUB_MENU`, `BUILD_OPTIONS`, `LOG_FILE`, `MIN_CONFIG`, `REBOOT_SUCCESS_LINE`.
- Dependencies/integration: heavily uses the config DSL (`DEFAULTS IF`, `DEFAULTS ELSE IF`, `:=` variables) and is meant to be `INCLUDE`d before test-specific includes.
- Risks: assumes directory layout under `${THIS_DIR}`, script-based power controls, and grub-style boot management; the defaults are x86/grub-centric and can be wrong for non-x86 or image-based boot targets unless overridden.
- Study notes: the `REBOOT` switch is implemented as a policy macro that fans out into `REBOOT_ON_*`, `POWEROFF_ON_*`, `DIE_ON_FAILURE`, and `STORE_FAILURES`, so later configs can stay terse.

## `sources/bpf-next/tools/testing/ktest/examples/include/min-config.conf`
- Purpose: example definitions for `make_min_config` runs that iteratively shrink a machine’s minimum bootable config.
- Important settings: `TEST_TYPE = make_min_config`; `OUTPUT_MIN_CONFIG`, `IGNORE_CONFIG`, `MIN_CONFIG_TYPE`, `TEST`, `USE_OUTPUT_MIN_CONFIG`; second test reuses the first output as `MIN_CONFIG`.
- Dependencies/integration: relies on `CONFIG_DIR`, `SSH`, `MULTI`, and `ktest.pl`’s `make_min_config` engine that edits `.config`, tests boot/test viability, and persists progress.
- Risks: long-running and stateful by design; the second test is gated on `${MULTI}` and assumes the first output file exists and is boot-valid.
- Study notes: good example of chaining test outputs across `TEST_START` sections without external scripting.

## `sources/bpf-next/tools/testing/ktest/examples/include/patchcheck.conf`
- Purpose: defines a per-commit validation workflow over a commit range, optionally generating a baseline warnings file first.
- Important settings: `PATCH_START`, `PATCH_END`, `DO_BUILD_TYPE`, `PATCH_CHECKOUT`, `PATCH_CONFIG`, `PATCH_TEST`, `PATCH_TEST_TYPE`, optional `WARNINGS_FILE`, `PATCH_START1`, and two `patchcheck` test variants.
- Dependencies/integration: depends on git history in `BUILD_DIR`, `CONFIG_DIR`, `SSH`, and `ktest.pl`’s `patchcheck` machinery for commit enumeration, build warnings scanning, boot/testing, and optional multi-compiler `MAKE_CMD`.
- Risks: the `make_warnings_file` section sets `CHECKOUT = ${PATCHCHECK_START}~1`, but this file defines `PATCH_START`/`PATCH_START1`, not `PATCHCHECK_START` in defaults; that looks brittle and may resolve unexpectedly. `PATCH_TEST` assumes a remote script exists.
- Study notes: shows how the DSL supports derived defaults (`DEFAULTS IF NOT DEFINED BUILD_TYPE`) and restart points (`PATCH_START1`) without changing the include file itself.

## `sources/bpf-next/tools/testing/ktest/examples/include/tests.conf`
- Purpose: compact library of common test modes: boot-only, build-only, randconfig, and boot+test.
- Important settings: default `BOOT_TYPE := oldconfig`, default `RUN_TEST := ${SSH} hackbench 50`; `TEST_START` branches for `boot`, `build`, `randconfig`, `randconfig && ${MULTI}`, and `test`.
- Dependencies/integration: expects a top-level config to set `TEST`, `MULTI`, machine identity, and usually `MIN_CONFIG`; consumed through `INCLUDE`.
- Risks: randconfig paths assume either `config-min-net` or `config-min` exists and is sufficiently minimal; otherwise failures are expected.
- Study notes: this is the clearest small example of the `TEST` config variable driving multiple `TEST_START IF` branches.

## `sources/bpf-next/tools/testing/ktest/examples/kvm.conf`
- Purpose: full example config for running `ktest.pl` against a KVM/libvirt guest.
- Important settings: `MACHINE = Guest`, `CONSOLE = virsh console ${MACHINE}`, `CLOSE_CONSOLE_SIGNAL = KILL`, `TEST := patchcheck`, `MULTI := 0`, `BITS := 64`, `REBOOT := empty`, `POST_INSTALL = ${SSH} /sbin/dracut ...`, `POWERCYCLE_AFTER_REBOOT`, `POWEROFF_AFTER_HALT`, override `POWER_CYCLE = virsh destroy ...; sleep 5; virsh start ...`.
- Dependencies/integration: includes `defaults.conf`, then all test libraries including `bootconfig.conf`; depends on `virsh`, remote dracut, and the guest being reachable by SSH.
- Risks: `POWER_CYCLE` uses shell command sequencing directly; there is no quoting/escaping layer in the config language, so portability depends on the host shell. The guest image is assumed Fedora-like due to `dracut`.
- Study notes: demonstrates `DEFAULTS OVERRIDE`, which exists specifically because `ktest.pl` forbids multiple definitions of the same option across default sections.

## `sources/bpf-next/tools/testing/ktest/examples/snowball.conf`
- Purpose: standalone embedded-board example for an ARM Snowball target booted via TFTP/scripted switching rather than grub.
- Important settings: hard-coded `THIS_DIR`, cross-compile `MAKE_CMD`, `ADD_CONFIG`, `TFTPBOOT`/`TFTPDEF`/`TFTPTEST`, `SWITCH_TO_GOOD`, `SWITCH_TO_TEST`, one skipped boot test and one active `make_min_config` test, plus `DEFAULTS` with `REBOOT_TYPE = script`, `CONSOLE = cat ...`, `TARGET_IMAGE`, `BUILD_TARGET`.
- Dependencies/integration: does not include `defaults.conf`; instead defines the required options directly for `ktest.pl`.
- Risks: highly environment-specific paths and toolchain; `POWER_CYCLE = echo use the thumb luke; read a` is demonstrative/manual rather than automatable.
- Study notes: useful contrast with the include-based examples because it shows the minimum direct config surface `ktest.pl` needs.

## `sources/bpf-next/tools/testing/ktest/examples/test.conf`
- Purpose: generic physical-machine example built from shared includes.
- Important settings: `MACHINE`, optional `BOX`, serial `CONSOLE`, `TEST := patchcheck`, `MULTI := 0`, `BITS := 64`, `REBOOT := empty`, `DO_POST_BUILD := git reset --hard`, `POST_BUILD = ${SSH} 'rm -rf /lib/modules/*-test*'; ${DO_POST_BUILD}`.
- Dependencies/integration: includes `defaults.conf`, `patchcheck.conf`, `tests.conf`, `bisect.conf`, and `min-config.conf`; relies on user-provided local power-cycle scripts from `defaults.conf`.
- Risks: `POST_BUILD` combines a remote cleanup and a local hard reset, so running against a dirty tree can destroy local changes if used unmodified.
- Study notes: illustrates the intended layering model: machine-specific base config + shared include libraries.

## `sources/bpf-next/tools/testing/ktest/examples/vmware.conf`
- Purpose: VMware-specific analogue of `kvm.conf`, using a named-pipe serial console and `vmrun` for power control.
- Important settings: `VMWARE_SERIAL_NAME`, `VMWARE_VM_NAME`, `VMWARE_VM_DIR`, `VMWARE_VM_BASE_DIR`, `CONSOLE = /usr/bin/ncat -U ...`, `VMWARE_HOST_TYPE`, `VMWARE_POWER_CYCLE = /usr/bin/vmrun -T ... reset ...`, plus the same guest-side `POST_INSTALL`/reboot timing controls as `kvm.conf`.
- Dependencies/integration: includes the same shared test files as `test.conf`; depends on `ncat`, `vmrun`, and correct VMware file naming.
- Risks: comments refer to `.kmx`, which is unusual compared with VMware’s more common `.vmx`; if literal, path assumptions may be wrong. The override comment still mentions `virsh`, indicating doc reuse rather than VMware-specific polish.
- Study notes: another concrete example of `DEFAULTS OVERRIDE` for virtualization-specific reboot semantics.

## `sources/bpf-next/tools/testing/ktest/ktest.pl`
- Purpose: the main Perl automation engine for kernel build/install/boot/test workflows, plus higher-level modes for bisect, patchcheck, minimum-config discovery, and warnings baselining.
- Important symbols: `%default` for global defaults; `%option_map` binding config names to runtime scalars; config parser functions `__read_config`, `process_variables`, `process_if`, `set_value`, `set_variable`; execution pipeline `build`, `install`, `monitor`, `do_run_test`, `success`, `fail`; specialized flows `bisect`, `patchcheck`, `config_bisect`, `make_min_config`, `make_warnings_file`.
- Dependencies/integration: uses Perl core modules plus shell tools (`make`, `git`, `ssh`, `scp`, bootloader utilities, `stty`, `tar`); consumes the custom config DSL implemented in this file; includes drive behavior entirely through parsed option values.
- Integration role: this file is both interpreter and orchestrator. It parses config includes/conditionals, resolves per-test option inheritance, enforces mandatory settings, shells out to build/install/boot commands, monitors console output, and persists logs/results.
- Risks: extensive shell interpolation with `sh -c` and config-provided fragments makes quoting fragile and execution highly trust-based; failures often depend on console regexes (`SUCCESS_LINE`, `call trace`, `Kernel panic -`), so false positives/negatives are possible. `POST_BUILD`/`POWER_CYCLE`/`REBOOT_SCRIPT` can be destructive because they are arbitrary shell.
- Study notes: the config language has two namespaces: temporary config variables via `:=` evaluated during parse, and runtime options via `=` resolved lazily per test with `${OPTION}` substitution. `DEFAULTS OVERRIDE` is enforced in `set_value`, and `TEST_START ITERATE` is tracked via `%repeat_tests`/`%repeats`.
- Study notes: `make_min_config` is the most algorithmic part besides bisecting; it parses Kconfig dependency structure from source Kconfig files, tries removing configs in dependency order, and treats successful boot/test as proof that options are removable.
- Study notes: console handling is PTY-based (`/dev/ptmx`), with `wait_for_input` multiplexing stdin and console so an operator can interact with the monitored console while the script runs.

## `sources/bpf-next/tools/testing/ktest/sample.conf`
- Purpose: reference/specification file for the `ktest.pl` config DSL and supported options rather than a runnable default profile.
- Important content: documents section syntax (`TEST_START`, `DEFAULTS`, `SKIP`, `ITERATE`, `OVERRIDE`, `IF`, `ELSE`, `INCLUDE`), temporary variables `:=`, option substitution, mandatory/default options, and all special test modes (`patchcheck`, `bisect`, `config_bisect`, `make_min_config`, `make_warnings_file`).
- Dependencies/integration: mirrors `ktest.pl` implementation and is effectively the human-facing schema for the parser in `__read_config()` and `%option_map`.
- Risks: because it is prose-heavy and not mechanically checked against the parser, doc/code drift is possible; several examples are intentionally destructive (`git reset --hard`, power control examples).
- Study notes: when reading `ktest.pl`, this file is the quickest way to map config syntax to runtime behavior and to see which options are default-only versus per-test.

## `sources/bpf-next/tools/testing/kunit/kunit-completion.sh`
- Purpose: bash completion wrapper for `kunit.py`.
- Important symbols: `_kunit_dir`, `_kunit()` function, calls to `${script} --list-cmds` and `${script} <subcmd> --list-opts`, and `complete -o default -F _kunit` registrations for `kunit.py`, `kunit`, and the relative path form.
- Dependencies/integration: requires bash-completion’s `_init_completion` helper and a working `kunit.py` that implements hidden `--list-cmds`/`--list-opts`.
- Risks: completion shells out on every completion request, so latency/failure behavior depends on Python startup and script correctness.
- Study notes: tight coupling to `kunit.py`’s hidden CLI inspection mode keeps option completion self-updating without duplicating parser state.

## `sources/bpf-next/tools/testing/kunit/kunit.py`
- Purpose: Python CLI front-end for configure/build/execute/parse KUnit workflows.
- Important symbols: request/result dataclasses (`KunitConfigRequest`, `KunitBuildRequest`, `KunitExecRequest`, `KunitRequest`, `KunitResult`), status enum `KunitStatus`, command handlers `run_handler`/`config_handler`/`build_handler`/`exec_handler`/`parse_handler`, and orchestration functions `config_tests`, `build_tests`, `exec_tests`, `parse_tests`, `run_tests`.
- Dependencies/integration: delegates kernel/build/run mechanics to `kunit_kernel.LinuxSourceTree`, parsing to `kunit_parser`, JSON export to `kunit_json`, and terminal output to `kunit_printer`; argparse subcommands expose the whole stack.
- Integration role: this is the stable CLI boundary. It normalizes arguments, constructs a source-tree object, chooses the workflow stage, and maps parser/build outcomes into process exit codes.
- Risks: `_list_tests()` is brittle: it calls `extract_tap_lines(output)` but then returns a regex-filtered pass over `output`, not over the extracted TAP lines, so behavior depends on the raw kernel-output iterator shape. Hidden argument rewriting in `massage_argv()` is deliberate but non-obvious.
- Study notes: `run` is config+build+exec+parse; `exec` assumes an already built tree; `parse` is the only subcommand that does not require a kernel tree. `get_default_jobs()` is careful about Python version and platform differences.

## `sources/bpf-next/tools/testing/kunit/kunit_config.py`
- Purpose: minimal parser/model for `.kunitconfig`/`.config` fragments.
- Important symbols: `KconfigEntry`, `Kconfig`, regexes `CONFIG_IS_NOT_SET_PATTERN` and `CONFIG_PATTERN`, plus `parse_file()` / `parse_from_string()`.
- Dependencies/integration: used by `kunit_kernel.py` to merge default fragments, validate generated `.config`, detect conflicts, and persist `last_used_kunitconfig`.
- Risks: parser only accepts straightforward `CONFIG_FOO=value` and `# CONFIG_FOO is not set` lines; anything more exotic raises `KconfigParseError`.
- Study notes: `write_to_file()` appends, so callers must remove existing files when they want replacement semantics; `is_subset_of()` treats absent entries as compatible only when the requested value is `n`.

## `sources/bpf-next/tools/testing/kunit/kunit_json.py`
- Purpose: convert parsed KUnit results into KernelCI-style JSON.
- Important symbols: `Metadata`, `_status_map`, recursive `_get_group_json()`, `get_json_result()`.
- Dependencies/integration: consumes `kunit_parser.Test` trees and is invoked from `kunit.py` when `--json` is set.
- Risks: status mapping is intentionally lossy: anything not explicitly mapped becomes `"FAIL"`, and metadata fields like `lab_name`, `kernel`, `job` are emitted as `None`.
- Study notes: the output root is always renamed to `"KUnit Test Group"`, regardless of the parsed top-level test name.

## `sources/bpf-next/tools/testing/kunit/kunit_kernel.py`
- Purpose: source-tree abstraction for configuring, building, and running KUnit kernels on UML or QEMU-backed architectures.
- Important symbols: constants for `.config`/`.kunitconfig`/output paths; operation classes `LinuxSourceTreeOperations`, `LinuxSourceTreeOperationsUml`, `LinuxSourceTreeOperationsQemu`; top-level `LinuxSourceTree`; helpers `get_parsed_kunitconfig()`, `_default_qemu_config_path()`, `_get_qemu_ops()`.
- Dependencies/integration: uses `subprocess`, `signal`, `threading`, `kunit_config`, and `qemu_config`; called exclusively through `kunit.py`.
- Integration role: this layer hides architecture-specific details from the CLI. It merges Kconfig fragments, runs `make olddefconfig`/`make`, starts UML or QEMU, streams test output, and validates that the requested Kconfig subset survived into the generated `.config`.
- Risks: `build_config()` writes Kconfig fragments with append semantics, so correctness relies on callers removing stale files first. `run_kernel()` enforces timeout in a side thread that prints exceptions and terminates the process; timeout reporting is operational rather than structured. QEMU launch hardcodes `-accel kvm`, `hvf`, `tcg`, which may be noisy on unsupported hosts.
- Study notes: `validate_config()` is important because it catches silently dropped options from unsatisfied dependencies; for UML it adds an explicit hint that some options may be unavailable and suggests switching `--arch`.

## `sources/bpf-next/tools/testing/kunit/kunit_parser.py`
- Purpose: recursive KTAP/TAP parser plus formatted incremental printer for KUnit output.
- Important symbols: `Test`, `TestStatus`, `TestCounts`, `LineStream`, regexes for KTAP/TAP headers and result lines, parsing functions `extract_tap_lines`, `parse_run_tests`, `parse_test`, `parse_test_result`, and presentation helpers `print_test`, `print_summary_line`.
- Dependencies/integration: used by `kunit.py` both for live parsed display and for building the tree later consumed by `kunit_json.py`.
- Integration role: turns raw kernel console output into structured nested test results while still emitting human-readable progress and summaries.
- Risks: parser is regex- and format-driven, so malformed or noisy output can become `FAILURE_TO_PARSE_TESTS`, `NO_TESTS`, or crash classification. End-of-output detection is tied to specific markers (`List of all partitions`, VFS panic, `reboot: System halted`).
- Study notes: the model distinguishes parser errors (`counts.errors`) from test failures/crashes; `bubble_up_test_results()` aggregates leaf counts upward, and `_summarize_failed_tests()` only emits a compressed failure list when total tests are high but failures remain under an arbitrary threshold.
