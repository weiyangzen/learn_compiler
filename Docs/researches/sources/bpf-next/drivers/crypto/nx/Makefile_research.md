# Research: sources/bpf-next/drivers/crypto/nx/Makefile

Source group: `group-001247-97dc83ad0177`
Grouped report: `Docs/researches/groups/group-001247-97dc83ad0177_research.md`

## `sources/bpf-next/drivers/crypto/nx/Makefile`
Purpose: object composition for NX encryption and compression modules. Important symbols/config: `nx-crypto.o` aggregates `nx.o` plus AES/SHA mode files and optional `nx_debugfs.o`; `nx-compress.o` is the shared 842 wrapper with platform-specific frontends `nx-compress-pseries.o` and `nx-compress-powernv.o`. Dependencies/integration: maps directly from the Kconfig symbols to module outputs `nx_crypto`, `nx_compress`, `nx_compress_pseries`, and `nx_compress_powernv`. Risks/study notes: the split shows a shared compression API layer (`nx-842.*`) with two transport/runtime implementations, while encryption is a single VIO-based module.
