# Research: sources/bpf-next/drivers/char/xilinx_hwicap/buffer_icap.c

Source group: `group-001090-a4c3646ec872`
Grouped report: `Docs/researches/groups/group-001090-a4c3646ec872_research.md`

## `sources/bpf-next/drivers/char/xilinx_hwicap/buffer_icap.c`
- Purpose: backend for BRAM-buffered HWICAP cores; stages configuration/readback words in on-core BRAM, then triggers ICAP transfers through control registers.
- Important symbols/config: register offsets `XHI_SIZE_REG_OFFSET`, `XHI_BRAM_OFFSET_REG_OFFSET`, `XHI_RNC_REG_OFFSET`, `XHI_STATUS_REG_OFFSET`; exported ops are `buffer_icap_get/set_configuration()`, `buffer_icap_get_status()`, `buffer_icap_reset()`.
- Dependencies/integration: uses `struct hwicap_drvdata` from `xilinx_hwicap.h` and big-endian MMIO helpers `in_be32/out_be32`; intended to fill a `hwicap_driver_config` vtable.
- Risks/study notes: all completion handling is polling with `XHI_MAX_RETRIES`; transfer size is capped by one 2 KiB BRAM window (`XHI_MAX_BUFFER_INTS`); reset is a magic write to the status register, with a comment that it may be a no-op on published cores.
