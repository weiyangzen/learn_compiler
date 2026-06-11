# Research: sources/bpf-next/drivers/edac/debugfs.c

Source group: `group-001279-937be9dd1b3f`
Grouped report: `Docs/researches/groups/group-001279-937be9dd1b3f_research.md`

## `sources/bpf-next/drivers/edac/debugfs.c`
- Purpose and integration: core EDAC debugfs support for fake error injection plus thin wrappers that create debugfs files/dirs under the EDAC hierarchy; MC sysfs setup calls `edac_create_debugfs_nodes()` for each memory controller.
- Important symbols and dependencies: top-level `edac_debugfs` dentry; `edac_fake_inject_write()` reads `mci->fake_inject_*` knobs, prints a debug message, and calls `edac_mc_handle_error()` with a synthetic CE or UE; helper wrappers expose `edac_debugfs_create_dir*`, `edac_debugfs_create_file`, and `edac_debugfs_create_x{8,16,32}`. Depends on debugfs and the MC core’s fake-injection fields.
- Risks and study notes: the file itself warns that fake injection exercises EDAC core handling only and not driver-specific decode logic; injected layer values are taken from writable debugfs state and rely on the core to catch bad coordinates later.
