# Research: sources/bpf-next/drivers/spi/spi-mxic.c

Source group: `group-003306-d7e451aa03ed`
Grouped report: `Docs/researches/groups/group-003306-d7e451aa03ed_research.md`

## `sources/bpf-next/drivers/spi/spi-mxic.c`

- Purpose: Macronix MX25F0A SPI controller driver with SPI-MEM execution, direct-mapped linear accesses, optional DTR/octal support, and optional pipelined NAND ECC integration.
- Important symbols/configuration: `struct mxic_spi` holds clocks, mapped registers, optional linear `dirmap` window, and ECC wrapper state; `mxic_spi_mem_prep_op_cfg()` builds controller op descriptors; `mxic_spi_mem_caps` advertises DTR, ECC, `swap16`, and per-op frequency support.
- Dependencies: SPI/SPI-MEM, runtime PM, three clocks (`ps_clk`, `send_clk`, `send_dly_clk`), optional `dirmap` memory resource, Macronix NAND ECC helper APIs (`mxic_ecc_*`).
- Integration role: probe registers both normal SPI transfer support (`transfer_one`) and SPI-MEM hooks (`exec_op`, dirmap create/read/write); when a dirmap exists, large reads/writes can bypass manual FIFO polling and optionally feed data through a pipelined ECC engine.
- Risks: controller timing is sensitive to clock phase and input delay setup; direct mapping only works if the `dirmap` resource is present; protocol validation is fairly permissive and relies on hardware support; ECC integration is optional and coupled to an external host-hardware engine registration flow.
- Study notes: split the file into three concerns: clock/timing setup, SPI-MEM/IP data path, and ECC wrapper glue. The `swap16` handling affects how data-pass mode is configured.
