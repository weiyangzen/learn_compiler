# Research: sources/bpf-next/arch/arm64/mm/ptdump_debugfs.c

Source group: `group-000743-32f37d6acb95`
Grouped report: `Docs/researches/groups/group-000743-32f37d6acb95_research.md`

## `sources/bpf-next/arch/arm64/mm/ptdump_debugfs.c`
- Purpose: tiny glue layer that exposes ptdump via a read-only `debugfs` file.
- Important symbols/config: `ptdump_show()` and `ptdump_debugfs_register()`, using `DEFINE_SHOW_ATTRIBUTE(ptdump)`.
- Dependencies/integration: calls `ptdump_walk()` with the registered `struct ptdump_info`; this is the user-visible entry point for `kernel_page_tables`.
- Risks/study notes: no policy here beyond wiring; behavior is wholly driven by the `ptdump_info` supplied by `ptdump.c`.
