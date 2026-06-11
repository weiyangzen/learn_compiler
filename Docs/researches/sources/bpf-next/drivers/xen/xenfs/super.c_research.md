# Research: sources/bpf-next/drivers/xen/xenfs/super.c

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/drivers/xen/xenfs/super.c`
- Purpose: registers the `xenfs` pseudo-filesystem and populates its root with small control files via `simple_fill_super()`. Important file tables are `xenfs_files` for guests and `xenfs_init_files` for the initial domain.
- Dependencies/integration: depends on `xen_xenbus_fops`, `xen_privcmd_fops`, and Dom0-only `xsd_*` / `xensyms_ops`; registration is skipped unless `xen_domain()` is true. Risks/study notes: surface area changes by domain role, so Dom0 mounts expose hypervisor-sensitive endpoints not present for ordinary guests.
