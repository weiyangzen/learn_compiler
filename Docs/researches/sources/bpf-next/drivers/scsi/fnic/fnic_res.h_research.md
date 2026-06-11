# Research: sources/bpf-next/drivers/scsi/fnic/fnic_res.h

Source group: `group-003203-8801868c67e1`
Grouped report: `Docs/researches/groups/group-003203-8801868c67e1_research.md`

## `sources/bpf-next/drivers/scsi/fnic/fnic_res.h`
Purpose: inline helpers for constructing firmware-visible WQ/RQ/copy-WQ descriptors plus resource-management declarations.

- Important symbols: `fnic_queue_wq_desc()`, `fnic_queue_wq_eth_desc()`, `fnic_queue_wq_copy_desc_icmnd_16()`, `fnic_queue_wq_copy_desc_itmf()`, `fnic_queue_wq_copy_desc_flogi_reg()`, `fnic_queue_wq_copy_desc_fip_reg()`, `fnic_queue_wq_copy_desc_fw_reset()`, `fnic_queue_wq_copy_desc_lunmap()`, `fnic_queue_rq_desc()`.
- ABI/binary-tooling relevance: this file is the closest visible representation of the firmware command ABI. It sets `hdr.type`, tag encoding, FC IDs via `hton24`, copies MACs/LUN/CDB bytes, and decides whether a WQ descriptor is FCoE-encapsulated.
- Dependencies: descriptor definitions from `wq_enet_desc.h`, `rq_enet_desc.h`, `fcpio.h`, and queue helpers from `vnic_*`.
- Integration role: submission paths in `fnic_fcs.c` and `fnic_scsi.c` call these helpers instead of populating descriptors inline, so they centralize host-to-firmware request format.
- Risks: almost no validation at this layer; callers must ensure lengths, queue availability, and endian-correct values before posting.
- Study notes: for firmware protocol understanding, this header and the completion decode logic in `fnic_scsi.c` form the request/response pair.
