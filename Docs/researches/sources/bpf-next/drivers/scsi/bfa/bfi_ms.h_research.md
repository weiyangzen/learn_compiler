# Research: sources/bpf-next/drivers/scsi/bfa/bfi_ms.h

Source group: `group-003188-5bf10cce78ed`
Grouped report: `Docs/researches/groups/group-003188-5bf10cce78ed_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfi_ms.h`
Purpose: extends the base BFI protocol with message definitions for IOCFC, FC port, FCXP, UF receive, login services, rport, ITNIM, IOIM, and TSKIM paths used by Fibre Channel operation.

Important symbols/configuration: `struct bfi_iocfc_cfg_s` and `struct bfi_iocfc_cfgrsp_s` define queue/config DMA layout exchanged during IOCFC initialization. FC port, FCXP, rport, ITNIM, IOIM, and task-management messages each have dedicated enums and packed request/response structs. Notable runtime enums include `enum bfi_ioim_status` and `enum bfi_tskim_status`, which are consumed directly in `bfad_im.c`.

Dependencies: builds on `bfi.h` plus FC-specific public headers `bfa_fc.h` and `bfa_defs_svc.h`. It supplies wire-format details for the lower BFA FC services that the visible driver shim calls.

Integration role: this header bridges the generic firmware interface to the actual FC initiator/control message sets used for login, remote-port management, I/O submission/completion, and task management. In this subset, it explains status codes and message structures referenced indirectly by callbacks and helpers.

Risks: same ABI/layout sensitivity as `bfi.h`, with additional protocol semantics. Completion status enums are contractually important; the comments around `enum bfi_ioim_status` encode host-driver behavior assumptions. Multiple structs include packed bitfields and network-order fields, so decoding/encoding mistakes can be subtle.

Study notes: for this subset, focus on `bfi_ioim_status`, `bfi_tskim_status`, FCXP send request/response, IOCFC config response (`pbc_cfg`, boot WWNs, queue regs), and rport/itnim message definitions. These give the semantic background for the driver callbacks and control paths in `bfad_im.c` and `bfad_bsg.c`.
