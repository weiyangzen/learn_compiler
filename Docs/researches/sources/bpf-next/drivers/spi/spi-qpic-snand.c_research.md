# Research: sources/bpf-next/drivers/spi/spi-qpic-snand.c

Source group: `group-003308-f7b5f83a18d3`
Grouped report: `Docs/researches/groups/group-003308-f7b5f83a18d3_research.md`

## `sources/bpf-next/drivers/spi/spi-qpic-snand.c`
- Purpose: Qualcomm QPIC SPI-NAND controller driver built on top of the QPIC NAND common engine. It exposes SPI-mem operations while offloading page/OOB ECC handling to the NAND host hardware engine.
- Important symbols/configuration: `struct qpic_spi_nand` binds the SPI controller view to the QPIC NAND controller, MTD, ECC engine, staging buffers, command/address fields, and mode flags (`oob_rw`, `page_rw`, `raw_rw`). `struct qpic_ecc` stores BCH/step/cw geometry and all precomputed controller config words. `qcom_spi_mem_ops` advertises `supports_op`/`exec_op`; `qcom_spi_mem_caps` sets `.ecc = true`.
- ECC integration: the driver registers a `nand_ecc_engine` with pipelined ops. `qcom_spi_ecc_init_ctx_pipelined()` chooses 4-bit or 8-bit ECC only, computes codeword layout, OOB layout, ECC buffer config, and reallocates BAM transaction state based on the page’s codeword count. `prepare_io_req` flips runtime flags; `finish_io_req` updates MTD ECC stats.
- Read/write engine: high-level flow splits into page read, OOB read, raw read, raw write, ECC write, OOB program, and block erase. These functions build BAM descriptor sequences with helpers from `nand-qpic-common.h` like `qcom_write_reg_dma()`, `qcom_read_data_dma()`, `qcom_submit_descs()`, and manipulate `NAND_READ_LOCATION_*` for codeword-local extraction.
- Opcode/model integration: `qcom_spi_cmd_mapping()` maps SPI NAND opcodes such as `READ`, `PROGRAM_EXECUTE`, `ERASE`, `GET/SET_FEATURE`, `READID`, and `RESET` onto QPIC controller commands. `qcom_spi_exec_op()` dispatches either page-style operations or simpler register-style ops.
- Risks/study notes: this file is tightly coupled to unseen `nand-qpic-common.h` helpers and register layouts, so modifications need cross-reading. Several paths special-case the last codeword, including a temporary duplication of the bad-block marker byte to satisfy current SPINAND expectations. ECC stats reflect hardware-reported corrected bytes, not exact bit count.
