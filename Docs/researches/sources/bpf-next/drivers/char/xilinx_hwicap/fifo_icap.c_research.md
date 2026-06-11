# Research: sources/bpf-next/drivers/char/xilinx_hwicap/fifo_icap.c

Source group: `group-001090-a4c3646ec872`
Grouped report: `Docs/researches/groups/group-001090-a4c3646ec872_research.md`

## `sources/bpf-next/drivers/char/xilinx_hwicap/fifo_icap.c`
- Purpose: backend for FIFO-based HWICAP cores; pushes/pulls configuration words through hardware FIFOs rather than BRAM staging.
- Important symbols/config: register map around `XHI_WF_OFFSET`, `XHI_RF_OFFSET`, `XHI_SZ_OFFSET`, `XHI_CR_OFFSET`, status/vacancy/occupancy helpers, and exported `fifo_icap_{get,set}_configuration/reset/flush_fifo/get_status`.
- Dependencies/integration: same `hwicap_drvdata` backend interface as the buffer version; uses big-endian MMIO and `XHI_SR_DONE_MASK` from the shared header.
- Risks/study notes: write/read loops are tight polling loops with retry limits; upstream read transactions are chunked by `XHI_MAX_READ_TRANSACTION_WORDS`; error handling is mostly `-EBUSY`/`-EIO`, so hardware-specific failure causes are not very observable.
