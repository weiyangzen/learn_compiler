# Research: sources/bpf-next/drivers/acpi/debugfs.c

Source group: `group-001031-c2b46ce883b1`
Grouped report: `Docs/researches/groups/group-001031-c2b46ce883b1_research.md`

## `sources/bpf-next/drivers/acpi/debugfs.c`
- Tiny init-only bridge that creates `/sys/kernel/debug/acpi` and exports the resulting `acpi_debugfs_dir` for other ACPI code.
- Important symbol is `acpi_debugfs_dir`; `acpi_debugfs_init()` is called from ACPI core init.
- Integration/risk notes: there is no error handling or teardown here, so users of the exported dentry need to tolerate a `NULL` root and lifetime is effectively the system lifetime.
