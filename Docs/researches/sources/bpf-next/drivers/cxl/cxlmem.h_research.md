# Research: sources/bpf-next/drivers/cxl/cxlmem.h

Source group: `group-001255-11d0423a878a`
Grouped report: `Docs/researches/groups/group-001255-11d0423a878a_research.md`

## `sources/bpf-next/drivers/cxl/cxlmem.h`
- Type-3 memory-device header: defines mailbox opcodes/payload structs, memdev state containers, poison/event/security/firmware state, and helper APIs around mailbox-driven device management.
- Important symbols: `struct cxl_memdev`, `struct cxl_memdev_state`, command return-code table (`CMD_CMD_RC_TABLE`), `enum cxl_opcode`, packed mailbox payload structs for identify / events / poison / FW / security, and helpers like `cxl_pmem_size()` and `to_cxl_memdev_state()`.
- Dependencies / integration: pulls in UAPI `linux/cxl_mem.h`, CXL event and mailbox headers, and the shared `cxl.h` object model. This header is the contract between PCI transport code and higher-level memdev, PMEM, security, EDAC, and firmware-upload code.
- Risks / study notes: packed structs and opcode tables are protocol-facing and must match spec exactly; return-code indexing assumes valid device return codes. Security / poison command bitmaps gate sysfs and debugfs features, so wrong enumeration propagates into user-visible behavior.
