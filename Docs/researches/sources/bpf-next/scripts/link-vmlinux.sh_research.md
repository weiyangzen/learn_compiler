# Research: sources/bpf-next/scripts/link-vmlinux.sh

Source group: `group-004189-e1db5736bcba`
Grouped report: `Docs/researches/groups/group-004189-e1db5736bcba_research.md`

## `sources/bpf-next/scripts/link-vmlinux.sh`
Purpose: final kernel image link orchestration, including `vmlinux` linking, `kallsyms`, `System.map`, optional BTF, table sorting, and cleanup. Key functions/configuration: `is_enabled()`, `vmlinux_link()`, `kallsyms()`, `sysmap_and_kallsyms()`, `mksysmap()`, `sorttable()`, many `CONFIG_*` gates (`KALLSYMS`, `DEBUG_INFO_BTF`, `LTO_CLANG`, `VMLINUX_MAP`, etc.). Dependencies: full Kbuild environment, compiler/linker tools, generated config, scripts like `kallsyms`, `gen-btf.sh`, `sorttable`, `tracepoint-update`. Integration role: critical build pipeline step that assembles the final kernel image and verifies kallsyms consistency across relinks. Risks/study notes: the multi-pass kallsyms flow is the core logic; subtle size/address shifts can require extra passes, and failures here are build-stopping.
