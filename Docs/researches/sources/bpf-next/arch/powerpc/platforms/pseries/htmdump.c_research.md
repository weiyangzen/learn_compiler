# Research: sources/bpf-next/arch/powerpc/platforms/pseries/htmdump.c

Source group: `group-000849-c2efef339f51`
Grouped report: `Docs/researches/groups/group-000849-c2efef339f51_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/htmdump.c`
- Purpose: debugfs-driven interface to PHYP Hardware Trace Macro operations and dump streams.
- Important symbols/config: global controls `nodeindex`, `nodalchipindex`, `coreindexonchip`, `htmtype`, `htmconfigure`, `htmstart`, `htmsetup`, `htmflags`; files include `trace`, `htmstatus`, `htminfo`, `htmcaps`, and `htmsystem_mem`. `htm_return_check()` normalizes HCALL return codes into file-operation semantics.
- Dependencies/integration: uses `htm_hcall_wrapper()` hypercalls, `arch_debugfs_dir`, and module init/exit; disabled in KVM guests.
- Risks/study notes: state is global rather than per-open/per-reader, so concurrent debugfs users share buffers and controls. Several read paths interpret structured output headers manually (`offset` at `+0x8`, entry count at `+0x10`), so ABI changes in H_HTM buffers would be fragile.
