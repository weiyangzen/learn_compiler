# Research: sources/bpf-next/drivers/net/ethernet/freescale/enetc/ntmp_private.h

Source group: `group-002454-c8582159cdf7`
Grouped report: `Docs/researches/groups/group-002454-c8582159cdf7_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/ntmp_private.h`
Purpose: private wire/layout definitions for ENETC NTMP request/response buffers and control descriptors, likely shared by ENETC command submission code and firmware-facing table-management paths.

Important symbols/configuration:
- `union netc_cbd` overlays NTMP request and response header layouts on one command buffer descriptor shape.
- Length packing is encoded by `NTMP_REQ_LEN`, `NTMP_RESP_LEN`, and `NTMP_LEN(req, resp)`.
- Command bits are split into single-bit op flags (`NTMP_CMD_DELETE`, `UPDATE`, `QUERY`, `ADD`) plus `NTMP_CMD_QU`.
- Access methods are encoded via `NTMP_ACCESS_METHOD` with entry-id, exact-key, search, and ternary-key modes.
- Response status is carried in `resp_hdr.error_rr` via `NTMP_RESP_ERROR` and `NTMP_RESP_RR`.

Dependencies:
- Relies on Linux endian types and bitfield helpers.
- Pulls table-specific payload structs such as `maft_keye_data` and `maft_cfge_data` from `<linux/fsl/ntmp.h>`.

Integration role:
- Defines the ABI-visible memory layout for descriptor rings and request payloads such as MAC filter add/query and RSS table update.
- `NETC_CBDR_BD_NUM`, `NETC_CBDRCIR_INDEX`, `NETC_CBDRCIR_SBE`, and `NETC_CBDR_CLEAN_WORK` indicate expected descriptor-ring management parameters elsewhere.

Risks:
- Layout correctness is critical; any mismatch in endianness, field packing, or flexible-array sizing (`rsst_req_update.groups[]`) will break device/firmware interoperability.
- Command model allows combined bits; callers must know which combinations are legal.

Study notes:
- Treat this as a protocol-layout header, not behavior logic.
- Cross-check table IDs and payload structs in `<linux/fsl/ntmp.h>` when following actual command construction paths.
