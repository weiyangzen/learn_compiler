# Research: sources/bpf-next/tools/testing/ktest/ktest.pl

Source group: `group-004570-fe1b5b765bf7`
Grouped report: `Docs/researches/groups/group-004570-fe1b5b765bf7_research.md`

## `sources/bpf-next/tools/testing/ktest/ktest.pl`
- Purpose: the main Perl automation engine for kernel build/install/boot/test workflows, plus higher-level modes for bisect, patchcheck, minimum-config discovery, and warnings baselining.
- Important symbols: `%default` for global defaults; `%option_map` binding config names to runtime scalars; config parser functions `__read_config`, `process_variables`, `process_if`, `set_value`, `set_variable`; execution pipeline `build`, `install`, `monitor`, `do_run_test`, `success`, `fail`; specialized flows `bisect`, `patchcheck`, `config_bisect`, `make_min_config`, `make_warnings_file`.
- Dependencies/integration: uses Perl core modules plus shell tools (`make`, `git`, `ssh`, `scp`, bootloader utilities, `stty`, `tar`); consumes the custom config DSL implemented in this file; includes drive behavior entirely through parsed option values.
- Integration role: this file is both interpreter and orchestrator. It parses config includes/conditionals, resolves per-test option inheritance, enforces mandatory settings, shells out to build/install/boot commands, monitors console output, and persists logs/results.
- Risks: extensive shell interpolation with `sh -c` and config-provided fragments makes quoting fragile and execution highly trust-based; failures often depend on console regexes (`SUCCESS_LINE`, `call trace`, `Kernel panic -`), so false positives/negatives are possible. `POST_BUILD`/`POWER_CYCLE`/`REBOOT_SCRIPT` can be destructive because they are arbitrary shell.
- Study notes: the config language has two namespaces: temporary config variables via `:=` evaluated during parse, and runtime options via `=` resolved lazily per test with `${OPTION}` substitution. `DEFAULTS OVERRIDE` is enforced in `set_value`, and `TEST_START ITERATE` is tracked via `%repeat_tests`/`%repeats`.
- Study notes: `make_min_config` is the most algorithmic part besides bisecting; it parses Kconfig dependency structure from source Kconfig files, tries removing configs in dependency order, and treats successful boot/test as proof that options are removable.
- Study notes: console handling is PTY-based (`/dev/ptmx`), with `wait_for_input` multiplexing stdin and console so an operator can interact with the monitored console while the script runs.
