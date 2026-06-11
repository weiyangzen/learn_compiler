# Research: sources/bpf-next/fs/lockd/Makefile

Source group: `group-003603-dc4c0c156c83`
Grouped report: `Docs/researches/groups/group-003603-dc4c0c156c83_research.md`

## `sources/bpf-next/fs/lockd/Makefile`
- Purpose: build description for the lockd subsystem and its generated XDR artifacts.
- Important symbols/configuration: `obj-$(CONFIG_LOCKD) += lockd.o`; optional objects behind `CONFIG_LOCKD_V4` and `CONFIG_PROC_FS`; `ccflags-y += -I$(src)` for trace includes; `xdrgen` phony target generates `../../include/linux/sunrpc/xdrgen/nlm4.h`, `nlm4xdr_gen.h`, and `nlm4xdr_gen.c` from `Documentation/sunrpc/xdr/nlm4.x`.
- Dependencies/integration: normal builds use checked-in generated files; regeneration depends on the Python-based `tools/net/sunrpc/xdrgen/xdrgen`.
- Risks: manual edits to generated XDR files will be overwritten; ABI-sensitive protocol updates require regenerating both declarations and source from the `.x` spec.
- Study notes: this file explains why both handwritten (`clnt4xdr.c`) and generated (`nlm4xdr_gen.c`) XDR code coexist.
