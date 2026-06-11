# Research: sources/bpf-next/drivers/char/xilinx_hwicap/xilinx_hwicap.c

Source group: `group-001090-a4c3646ec872`
Grouped report: `Docs/researches/groups/group-001090-a4c3646ec872_research.md`

## `sources/bpf-next/drivers/char/xilinx_hwicap/xilinx_hwicap.c`
- Purpose: top-level character driver exposing `/dev/icap*` for user-space FPGA configuration/readback, with runtime selection between buffer-backed and FIFO-backed hardware backends.
- Important symbols/config: `hwicap_drvdata`, `hwicap_driver_config`, family-specific `config_registers` tables (`v2/v4/v5/v6`), packet helpers such as `hwicap_command_desync()` and `hwicap_get_configuration_register()`, and fops `hwicap_read/write/open/release`.
- Dependencies/integration: platform driver matched by DT compatibles `xlnx,opb-hwicap-1.00.b` and `xlnx,xps-hwicap-1.00.a`; uses `device_get_match_data()` to choose backend ops and `xlnx,family` to choose register numbering.
- Risks/study notes: device count is hard-limited to `HWICAP_DEVICES 1` with fixed major/minor; read/write logic keeps 1-3 byte carry buffers for non-word-sized user requests; `hwicap_read()` computes `bytes_remaining = bytes_to_read & 3` after forcing word alignment, so leftover-byte buffering looks ineffective and is worth closer review.
