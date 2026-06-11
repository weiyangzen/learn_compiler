# Research: sources/bpf-next/tools/testing/selftests/gpio/gpio-mockup.sh

Source group: `group-004617-5803f7c41d8a`
Grouped report: `Docs/researches/groups/group-004617-5803f7c41d8a_research.md`

## `sources/bpf-next/tools/testing/selftests/gpio/gpio-mockup.sh`
- Purpose: main kselftest for the `gpio-mockup` module, validating module parameter parsing, dynamic/manual range allocation, line functionality, bias/active-low behavior, and optional full/random coverage.
- Important symbols/config: CLI flags `-f/-r/-t/-v`, `insmod_test()` for range scenarios, overridable helpers `get_line/set_line/release_line`, and debugfs-backed mock validation through `$DEBUGFS/gpio-mockup/...`.
- Integration/risk/study: works with either cdev v2, deprecated cdev v1, or deprecated sysfs backend; `gpio-mockup-cdev` is the active userspace exerciser. Risks are mostly shell timing and environment sensitivity: requires root, mounted debugfs, and can skip full tests if `/dev/gpiochip0` already exists to avoid conflicts.
