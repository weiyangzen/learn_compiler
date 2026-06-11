# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_coredump.c

Source group: `group-002413-745d889e93ca`
Grouped report: `Docs/researches/groups/group-002413-745d889e93ca_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_coredump.c`
- Purpose: implements firmware/driver coredump retrieval, crashdump copying, and packaging of dump metadata into BNXT-specific segment and trailer records.
- Important symbols/configuration: `bnxt_bstore_to_seg_id[]` maps backing-store context types to coredump segment IDs; `bnxt_hwrm_dbg_dma_data()` is the generic multi-segment HWRM DMA fetch loop; `bnxt_hwrm_dbg_coredump_{list,initiate,retrieve}()` wrap firmware dump commands; `bnxt_fill_coredump_seg_hdr()`, `bnxt_fill_coredump_record()`, and `bnxt_fill_drv_seg_record()` build the on-buffer metadata; `__bnxt_get_coredump()` assembles live/driver dumps, while `bnxt_copy_crash_dump()` serves pre-captured crash data from host DDR.
- Dependencies: depends on HWRM request helpers from `bnxt_hwrm.h`, dump record layouts/macros from `bnxt_coredump.h`, backing-store helpers from `bnxt.h` (`bnxt_copy_ctx_mem`, `bnxt_bs_trace_avail`, `bnxt_bstore_to_trace`, `bp->ctx`, `bp->fw_crash_mem`), and optional TEE firmware support for SoC DDR crashdump copies.
- Integration role: provides the binary dump payloads later exposed through ethtool/devlink health dump paths. It is also the bridge between firmware-reported coredump segments and locally stored driver context/backing-store segments.
- Risks: buffer accounting is delicate. `BNXT_COREDUMP_BUF_LEN()` reserves trailer space, and the code mixes “predicted” firmware length with actual retrieved length; partial segment retrievals, `-ENOBUFS`, or unexpected zero-segment lists can truncate output. Command-line capture reads user memory and falls back to `current->comm`.
- Study notes: trace the control flow from `bnxt_get_coredump_length()` to `bnxt_hwrm_get_dump_len()` and then `bnxt_get_coredump()`. The most reusable pattern is the sequence-numbered HWRM DMA loop in `bnxt_hwrm_dbg_dma_data()`.
