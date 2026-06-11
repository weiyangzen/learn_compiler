# Research: sources/bpf-next/arch/sh/kernel/vmcore_info.c

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/kernel/vmcore_info.c`
- Purpose: exports SH-specific crash-dump metadata into vmcoreinfo.
- Important symbols/config: under `CONFIG_NUMA` it records `node_data` symbol/length; under `CONFIG_X2TLB` it emits config presence.
- Dependencies/integration: consumed by kdump/crash analysis tooling through generic `VMCOREINFO_*` macros.
- Risks/study notes: intentionally minimal; usefulness depends on matching crash tools understanding these exported fields.
