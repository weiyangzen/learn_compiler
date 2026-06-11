# Research: sources/bpf-next/drivers/infiniband/ulp/srpt/ib_dm_mad.h

Source group: `group-002014-5923a5dc67d6`
Grouped report: `Docs/researches/groups/group-002014-5923a5dc67d6_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/srpt/ib_dm_mad.h`
Purpose: device-management MAD wire definitions used by SRPT for InfiniBand discovery / management replies.

Important symbols and configuration:
- DM status codes: `DM_MAD_STATUS_UNSUP_METHOD`, `..._UNSUP_METHOD_ATTR`, `..._INVALID_FIELD`, `..._NO_IOC`.
- DM attribute IDs: `DM_ATTR_CLASS_PORT_INFO`, `DM_ATTR_IOU_INFO`, `DM_ATTR_IOC_PROFILE`, `DM_ATTR_SVC_ENTRIES`.
- ABI structs:
  - `ib_dm_mad`: exact 64-byte management header plus payload.
  - `ib_dm_iou_info`, `ib_dm_ioc_profile`, `ib_dm_svc_entries`.

Dependencies:
- `rdma/ib_mad.h` and Linux integer types.

Integration role:
- Provides the wire-format contracts consumed in `ib_srpt.c` MAD handlers.
- The comments explicitly tie layouts to InfiniBand Architecture spec sections and `IB_MGMT_DEVICE_HDR` / `IB_MGMT_DEVICE_DATA` sizing.

Risks:
- Strong ABI sensitivity: size/layout mismatches would corrupt on-wire MADs.
- The code comments note that SRPT does not use RMPP despite embedding the header; that assumption matters for maximum payload size.

Study notes:
- Treat this as protocol schema, not business logic.
- Cross-check field meanings with the corresponding `srpt_get_*()` helpers in `ib_srpt.c`.
