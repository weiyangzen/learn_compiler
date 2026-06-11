# Research: sources/bpf-next/include/uapi/fwctl/fwctl.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/fwctl/fwctl.h`
- Purpose: generic firmware-control ioctl ABI shared across device families.
- Important symbols/configuration: ioctl type `FWCTL_TYPE`; commands `FWCTL_INFO` and `FWCTL_RPC`; `enum fwctl_device_type` dispatches device-specific schemas; `enum fwctl_rpc_scope` encodes security/privilege scope from configuration access to full debug write; `struct fwctl_info` and `struct fwctl_rpc` are size-prefixed, extensible ioctl payloads.
- Dependencies/integration: base header for the `fwctl/*` device-family headers. Device-specific `out_device_data` and RPC buffer formats are selected by `out_device_type`.
- Risks: the contract relies on zeroing unknown tail bytes and reserved fields, with `E2BIG`/`EOPNOTSUPP` distinguishing compatibility vs unsupported semantics; `scope` is security-sensitive and may taint the kernel for debug-write modes.
- Study notes: this file establishes the compatibility model for the whole FWCTL subsystem; the size-first ioctl pattern is the key convention.
