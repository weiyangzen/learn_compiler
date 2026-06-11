# Research: sources/bpf-next/include/linux/kho/abi/kexec_metadata.h

Source group: `group-003769-7e89119b433d`
Grouped report: `Docs/researches/groups/group-003769-7e89119b433d_research.md`

## `sources/bpf-next/include/linux/kho/abi/kexec_metadata.h`
- Purpose: defines an optional KHO subtree payload for simple metadata about the kexec chain.
- Important symbols/config: versioning is local to this subtree via `KHO_KEXEC_METADATA_VERSION`; node name is `KHO_METADATA_NODE_NAME`.
- Data layout/integration: `struct kho_kexec_metadata` is a packed plain-C struct with `version`, `previous_release`, and `kexec_count`. The comments state it is registered independently via `kho_add_subtree()`, so it does not version the whole KHO ABI.
- Risks/study notes: relies on `__NEW_UTS_LEN` as a stable uABI constant. Since it is `__packed`, any extension must be versioned carefully to avoid silent layout mismatches.
