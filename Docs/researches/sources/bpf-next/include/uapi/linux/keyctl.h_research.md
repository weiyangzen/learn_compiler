# Research: sources/bpf-next/include/uapi/linux/keyctl.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/keyctl.h`
Purpose: command IDs and payload structs for the `keyctl` syscall family and keyring subsystem. Important symbols: special keyring IDs `KEY_SPEC_*`, request-key defaults, command IDs `KEYCTL_*`, DH/KDF/public-key structs, move flag `KEYCTL_MOVE_EXCL`, and capability bitsets `KEYCTL_CAPS*`. Dependencies/integration: only `<linux/types.h>`; used by keyutils/libc to drive kernel keyrings, public-key ops, and notifications. Risks/study notes: syscall multiplexing means numeric command IDs are the ABI; several structs carry user pointers, and capability arrays are bit-packed by byte index rather than one flat mask.
