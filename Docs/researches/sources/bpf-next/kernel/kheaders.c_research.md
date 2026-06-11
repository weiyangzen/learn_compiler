# Research: sources/bpf-next/kernel/kheaders.c

Source group: `group-003918-0971a66dd1ff`
Grouped report: `Docs/researches/groups/group-003918-0971a66dd1ff_research.md`

## `sources/bpf-next/kernel/kheaders.c`
Purpose: exposes a compressed tarball of kernel headers through sysfs for tooling such as BPF/tracing build workflows.

Important symbols/configuration:
- Inline assembly emits `kernel_headers_data` / `kernel_headers_data_end` by `.incbin "kernel/kheaders_data.tar.xz"`.
- Sysfs binary attribute: `kheaders_attr` created as read-only `kheaders.tar.xz`.
- Module hooks: `ikheaders_init()` / `ikheaders_cleanup()`.

Dependencies:
- Relies on generated artifact `kernel/kheaders_data.tar.xz`.
- Publishes under global `kernel_kobj`.

Integration role:
- Simple distribution mechanism from build output into runtime sysfs.

Risks:
- Build/package dependency on the embedded tarball is implicit in the `.incbin`.
- No validation of embedded payload; sysfs file size is trusted from linker symbols.

Study notes:
- ABI surface is the sysfs filename and raw byte contents; tooling consuming it depends on that path and compression format.
