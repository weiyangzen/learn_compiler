# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_sriov.h

Source group: `group-002415-42cc07174ba8`
Grouped report: `Docs/researches/groups/group-002415-42cc07174ba8_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_sriov.h`
- Purpose: public SR-IOV interface for the driver and compile-time guard macros for forwarded-response sizing.
- Important symbols: `BNXT_FWD_RESP_SIZE_ERR`, `BNXT_EXEC_FWD_RESP_SIZE_ERR`, `BNXT_REJ_FWD_RESP_SIZE_ERR`, `BNXT_VF_MIN_RSS_CTX`, `BNXT_VF_MAX_RSS_CTX`, `BNXT_VF_MIN_L2_CTX`, `BNXT_VF_MAX_L2_CTX`, plus prototypes for VF ndo handlers and SR-IOV lifecycle helpers.
- Dependencies: relies on HWRM request struct layouts from the firmware ABI headers because the size macros use `offsetof()` into HWRM input structs.
- Integration role: ties `bnxt_sriov.c` into the rest of the driver and centralizes the request-size safety checks used before copying encapsulated VF/PF messages.
- Risks: these macros are ABI-sensitive; if HWRM struct layouts change, the bounds logic must stay aligned with firmware definitions.
- Study notes: the header is thin but important because the size macros explain why forwarded request/response helpers in `bnxt_sriov.c` reject oversized messages before memcpy.
