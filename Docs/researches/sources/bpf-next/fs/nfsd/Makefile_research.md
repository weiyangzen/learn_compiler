# Research: sources/bpf-next/fs/nfsd/Makefile

Source group: `group-003616-881dd5a7eeda`
Grouped report: `Docs/researches/groups/group-003616-881dd5a7eeda_research.md`

## `sources/bpf-next/fs/nfsd/Makefile`
- Purpose: Kbuild manifest for the NFSD server.
- Important symbols/configuration: `ccflags-y += -I$(src)` supports local trace headers; `nfsd-y` lists the core server objects; conditional object lists follow Kconfig for protocol versions, ACLs, pNFS layouts, LOCALIO, and debugfs. The `xdrgen` phony target regenerates checked-in NFSv4.1 XDR sources from `.x` definitions.
- Dependencies/integration: Ties server feature selection from Kconfig to compiled units and documents the workflow for generated XDR code.
- Risks/study notes: The generated `nfs4xdr_gen.{h,c}` files are source-controlled; normal builds do not regenerate them. This matters if studying ABI/wire changes because the checked-in generated sources, not the `.x` spec alone, are what the kernel builds.
