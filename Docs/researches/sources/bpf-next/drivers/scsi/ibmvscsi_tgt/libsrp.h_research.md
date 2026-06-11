# Research: sources/bpf-next/drivers/scsi/ibmvscsi_tgt/libsrp.h

Source group: `group-003209-7c58dc056023`
Grouped report: `Docs/researches/groups/group-003209-7c58dc056023_research.md`

## `sources/bpf-next/drivers/scsi/ibmvscsi_tgt/libsrp.h`
- Purpose: public declarations for the SRP helper layer used by the target driver.
- Important symbols/config: protocol enums for CRQ valid bits, formats, init messages, transport events, status codes, OS types, and task attributes; buffer/pool types `struct srp_buf`, `struct srp_queue`, `struct srp_target`, `struct iu_entry`; callback typedef `srp_rdma_t`.
- Dependencies: `linux/kfifo.h`, `scsi/srp.h`, and forward declaration of `struct ibmvscsis_cmd`.
- Integration role: this header provides the boundary between generic SRP buffer management and the IBM-specific target transport code.
- Risks/study notes: `srp_cmd_direction()` is a compact but asymmetric rule that treats any outbound descriptor nibble as write-to-target and otherwise read-from-target; consumers must already know whether “no descriptors” means `DMA_NONE` elsewhere.
