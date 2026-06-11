# Research: sources/bpf-next/drivers/crypto/nx/nx.c

Source group: `group-001247-97dc83ad0177`
Grouped report: `Docs/researches/groups/group-001247-97dc83ad0177_research.md`

## `sources/bpf-next/drivers/crypto/nx/nx.c`
Purpose: core NX encryption driver glue for VIO registration, OF capability parsing, algorithm registration, context allocation, scatterlist translation, and synchronous hypervisor-call execution. Important symbols: `nx_hcall_sync()`, `nx_build_sg_list()`, `nx_walk_and_build()`, `nx_build_sg_lists()`, `nx_ctx_init()`, OF parsers `nx_of_update_*()`, `nx_register_algs()`, `nx_crypto_ctx_init()` plus per-mode init wrappers, and module-wide `nx_driver`. Dependencies/integration: central dependency hub for all `nx-aes-*`, `nx-sha*`, `nx_debugfs`, VIO transport, and OF properties; contexts allocate 4K-aligned CPB/SG regions and optionally a second CPB page for AEAD. Risks/study notes: algorithm availability is gated entirely by parsed OF capability tables; `trim_sg_list()`/chunking logic is critical for block alignment; `nx_remove()` appears to unregister SHA-512 and SHA-256 with swapped slot constants, which is a concrete review point.
