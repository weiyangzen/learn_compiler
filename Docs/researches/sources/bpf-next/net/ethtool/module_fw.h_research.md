# Research: sources/bpf-next/net/ethtool/module_fw.h

Source group: `group-004059-949fef87abe9`
Grouped report: `Docs/researches/groups/group-004059-949fef87abe9_research.md`

## `sources/bpf-next/net/ethtool/module_fw.h`
- Purpose: shared declarations for module firmware flashing state and notification plumbing.
- Important symbols: `struct ethnl_module_fw_flash_ntf_params`, `struct ethtool_module_fw_flash_params`, `struct ethtool_cmis_fw_update_params`, `struct ethtool_module_fw_flash`, plus declarations for notification helpers and `ethtool_cmis_fw_update()`.
- Dependencies: `uapi/linux/ethtool.h` for userspace-visible constants and `netlink.h` for socket-private types.
- Integration role: contract layer between `module.c` and the CMIS update implementation elsewhere. It packages per-request metadata, firmware pointer, and workqueue state.
- Risks: tiny but central header; field semantics matter for lifetime and notification routing, especially `closed_sock`, `portid`, and `seq`.
- Study notes: read together with `module.c`; on its own this header mostly defines the async flash work item shape.
