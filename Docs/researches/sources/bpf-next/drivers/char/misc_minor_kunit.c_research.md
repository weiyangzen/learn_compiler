# Research: sources/bpf-next/drivers/char/misc_minor_kunit.c

Source group: `group-001087-40325d1869c8`
Grouped report: `Docs/researches/groups/group-001087-40325d1869c8_research.md`

## `sources/bpf-next/drivers/char/misc_minor_kunit.c`
- Purpose: KUnit coverage for misc-device minor allocation, duplicate handling, reopening, and `/dev` node openability.
- Important symbols: sample devices `dev_static_minor`, `dev_misc_dynamic_minor`; parameterized range table `miscdev_test_ranges`; helper `miscdev_find_minors()` discovers available fixed minors at runtime; `miscdev_test_can_open()` creates a device node with `init_mknod()`, opens it, then unlinks it.
- Dependencies/configuration: depends on KUnit, misc core, VFS helpers, and init syscalls; tests both normal suites and `__init`-section tests via `kunit_test_init_section_suite`.
- Integration role: directly validates `drivers/char/misc.c` behavior, especially around `MISC_DYNAMIC_MINOR`, duplicate names, duplicate minors, and reuse after failed registration.
- Risks/study notes: `is_valid_dynamic_minor()` encodes the contract that dynamic minors must be `> MISC_DYNAMIC_MINOR`; several tests are regression-oriented for leaks/collisions, so they document historical allocator bugs better than comments in `misc.c`.
