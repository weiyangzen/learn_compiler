# Research: sources/bpf-next/drivers/scsi/qla4xxx/ql4_bsg.c

Source group: `group-003269-3f5ce47fc13d`
Grouped report: `Docs/researches/groups/group-003269-3f5ce47fc13d_research.md`

## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_bsg.c`
- Purpose: vendor-specific BSG request handling for flash/NVRAM access, ACB retrieval, restore-defaults, and diagnostic mailbox/loopback operations.
- Important symbols/config: handlers `qla4xxx_read_flash`, `qla4xxx_update_flash`, `qla4xxx_read_nvram`, `qla4xxx_bsg_get_acb`, `qla4xxx_execute_diag_cmd`, `qla4xxx_execute_diag_loopback_cmd`; dispatcher `qla4xxx_process_vendor_specific()` and top-level `qla4xxx_bsg_request()`.
- Dependencies: iSCSI BSG interfaces, DMA-coherent buffers, mailbox commands, qla4xxx flash/NVRAM helpers, and 83xx loopback config helpers from `ql4_83xx.c`.
- Integration role: userspace management/diagnostic path. It translates BSG payloads into firmware operations and returns either copied buffers or mailbox status arrays.
- Risks: many operations are blocked during reset or PCI offline state, but flash-state serialization is manual (`ha->flash_state`); payload lengths and offsets are validated only per operation; loopback diagnostics temporarily reconfigure port state and wait on completions/timeouts.
- Study notes: map command IDs from `ql4_bsg.h` to handlers here, then trace any handler that delegates into mailbox or 83xx config flows.
