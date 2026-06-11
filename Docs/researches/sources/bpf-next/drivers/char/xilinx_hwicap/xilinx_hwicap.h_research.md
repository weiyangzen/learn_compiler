# Research: sources/bpf-next/drivers/char/xilinx_hwicap/xilinx_hwicap.h

Source group: `group-001090-a4c3646ec872`
Grouped report: `Docs/researches/groups/group-001090-a4c3646ec872_research.md`

## `sources/bpf-next/drivers/char/xilinx_hwicap/xilinx_hwicap.h`
- Purpose: shared HWICAP definitions for both backends and the top-level driver.
- Important symbols/config: `struct hwicap_drvdata`, backend vtable `struct hwicap_driver_config`, packet constants/commands, config-register numbering struct, status masks, and inline packet constructors `hwicap_type_1_read/write()`.
- Dependencies/integration: central ABI between `xilinx_hwicap.c`, `buffer_icap.c`, and `fifo_icap.c`.
- Risks/study notes: many constants encode the FPGA configuration packet format directly, so this header is the key place to understand register transactions and device-family differences.
