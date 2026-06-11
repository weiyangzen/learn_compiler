# Research: sources/bpf-next/drivers/scsi/qla2xxx/qla_nvme.h

Source group: `group-003264-fc1718bd2f34`
Grouped report: `Docs/researches/groups/group-003264-fc1718bd2f34_research.md`

## `sources/bpf-next/drivers/scsi/qla2xxx/qla_nvme.h`

- Purpose: shared NVMe/FC definitions for qla2xxx. It declares per-request private state, remote-port wrapper state, NVMe IOCB/PT-LS4 packet formats, queue constants, and exported prototypes.
- Important symbols: `struct nvme_private` tracks a single outstanding `sp`, completion work, and abort work for transport-originated requests. `struct qla_nvme_rport` ties transport remote-port private data back to `fc_port`. Wire layouts are `struct cmd_nvme`, `struct pt_ls4_request`, and `struct pt_ls4_rx_unsol`. Control flags include `CF_ADMIN_ASYNC_EVENT`, `CF_NVME_FIRST_BURST_ENABLE`, and the `CF_LS4_*` responder/originator modes.
- Dependencies: includes FC UAPI headers, `linux/nvme-fc-driver.h`, and qla driver headers for core types and DSD descriptors.
- Integration role: this header is the ABI used by `qla_nvme.c` when building outgoing NVMe IOCBs and decoding unsolicited LS receive packets. The function prototypes expose the NVMe registration/request entry points to the rest of the driver.
- Risks: the struct layouts are firmware-facing and endian-sensitive. The “single `sp` per `nvme_private`” model means callers must treat each private block as request-scoped. Constants like `COMMAND_NVME`, `PT_LS4_REQUEST`, and payload offsets are protocol values, not arbitrary enums.
- Study notes: compare `cmd_nvme` fields against `qla2x00_start_nvme_mq()` and `pt_ls4_*` fields against `qla_nvme_lsrjt_pt_iocb()` / `qla2xxx_process_purls_iocb()`.
