# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_coredump.h

Source group: `group-002413-745d889e93ca`
Grouped report: `Docs/researches/groups/group-002413-745d889e93ca_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_coredump.h`
- Purpose: shared coredump ABI header for BNXT-specific dump headers, trailer records, DMA helper metadata, and public coredump APIs.
- Important symbols/configuration: on-dump record formats `bnxt_coredump_segment_hdr`, `bnxt_coredump_record`, `bnxt_driver_segment_record`; segment ID namespace (`BNXT_CTX_MEM_SEG_*`, `BNXT_VER_GET_COMP_ID`, `BNXT_DRV_COMP_ID`); fixed buffer sizes (`BNXT_CRASH_DUMP_LEN`, `COREDUMP_LIST_BUF_LEN`, `COREDUMP_RETRIEVE_BUF_LEN`); DMA aggregation helper `bnxt_hwrm_dbg_dma_info`; `BNXT_COREDUMP_BUF_LEN(len)` reserves the final `bnxt_coredump_record`.
- Dependencies: includes time/utsname/rtc kernel headers and uses `BNXT_CTX_*` values from `bnxt.h`; also relies on HWRM debug constants from Broadcom HSI headers for request flags.
- Integration role: consumed by coredump collection code and by higher-level callers that need lengths or binary dump generation.
- Risks: these structs are effectively a binary format contract; field size/order changes would break consumers. The segment ID definitions mix generated offsets (`0x200 + ctx type`) with fixed small IDs for trace/log segments, so readers must not assume one contiguous range.
- Study notes: treat this as the dump file format reference. `BNXT_COREDUMP_BUF_LEN()` explains why the `.c` code leaves space at the end for the final summary record.
