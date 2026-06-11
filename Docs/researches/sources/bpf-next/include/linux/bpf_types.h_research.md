# Research: sources/bpf-next/include/linux/bpf_types.h

Source group: `group-003746-6332b13ace32`
Grouped report: `Docs/researches/groups/group-003746-6332b13ace32_research.md`

## `sources/bpf-next/include/linux/bpf_types.h`
- Purpose: config-dependent registry list for BPF program types, map types, and link types, consumed through macro redefinition by other compilation units.
- Important symbols:
  - `BPF_PROG_TYPE(...)` entries map UAPI program types to internal operation family names and context types.
  - `BPF_MAP_TYPE(...)` entries map UAPI map types to internal `bpf_map_ops` symbols.
  - `BPF_LINK_TYPE(...)` enumerates supported link families.
- Configuration/state:
  - Availability depends heavily on `CONFIG_NET`, `CONFIG_BPF_EVENTS`, `CONFIG_CGROUP_BPF`, `CONFIG_INET`, `CONFIG_BPF_JIT`, `CONFIG_BPF_LSM`, `CONFIG_NETFILTER_BPF_LINK`, etc.
- Dependencies: macro consumers must define `BPF_PROG_TYPE`, `BPF_MAP_TYPE`, and/or `BPF_LINK_TYPE` before inclusion.
- Integration role: central declarative list used to generate extern declarations, tables, or switch-like registrations without duplication.
- Risks:
  - Order and macro expansion semantics matter.
  - Adding/removing entries changes generated declarations across the build.
- Study notes: read this together with macro redefinitions in `bpf.h` or table-building source files to see how it is consumed.
