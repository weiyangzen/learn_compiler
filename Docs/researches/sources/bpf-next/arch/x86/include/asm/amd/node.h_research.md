# Research: sources/bpf-next/arch/x86/include/asm/amd/node.h

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/include/asm/amd/node.h`
- Purpose: shared AMD node/SMN helper declarations.
- Important symbols/config: `MAX_AMD_NUM_NODES`, `AMD_NODE0_PCI_SLOT`, `amd_node_get_func()`, `amd_num_nodes()`, `amd_smn_{read,write,hsmp_rdwr}()`, and `smn_read_register()` helper for polling APIs.
- Dependencies/integration: depends on topology helpers and PCI; config-gated on `CONFIG_AMD_NODE`.
- Risks/study notes: SMN accessors return `-ENODEV` when unsupported, so callers must treat them as optional platform facilities.
