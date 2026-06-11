# Research: sources/bpf-next/fs/vboxsf/vboxsf_wrappers.c

Source group: `group-003682-34429301e140`
Grouped report: `Docs/researches/groups/group-003682-34429301e140_research.md`

## `sources/bpf-next/fs/vboxsf/vboxsf_wrappers.c`
Purpose: thin RPC wrapper layer that marshals kernel data into VirtualBox HGCM requests for the shared-folder service.

- Important symbols: `vboxsf_connect()/disconnect()` manage the global HGCM client ID; `vboxsf_call()` is the common transport; wrappers like `vboxsf_map_folder`, `vboxsf_create`, `vboxsf_read`, `vboxsf_write`, `vboxsf_dirinfo`, `vboxsf_fsinfo`, `vboxsf_readlink`, and `vboxsf_symlink` fill protocol structs from `shfl_hostintf.h`.
- Dependencies: VirtualBox guest device APIs (`vbg_get_gdev`, `vbg_hgcm_call`, `vbg_status_code_to_errno`) and the packed protocol definitions.
- Integration role: isolates transport details from the VFS-facing code. Upper layers operate in Linux types and host-path abstractions; this layer converts them into exact HGCM parameter descriptors.
- Risks: all ABI correctness sits here: wrong parameter type, size, or direction bit will corrupt host communication. `vboxsf_call()` returns Linux errnos derived from VirtualBox status codes, so callers must still interpret protocol result fields separately.
- Study notes: several wrappers show the protocol idiom “transport succeeded, semantic result is in output fields”, especially `vboxsf_create()` and `vboxsf_dirinfo()`.
