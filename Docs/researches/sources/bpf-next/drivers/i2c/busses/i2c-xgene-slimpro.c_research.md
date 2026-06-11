# Research: sources/bpf-next/drivers/i2c/busses/i2c-xgene-slimpro.c

Source group: `group-001916-8c4eafeb0436`
Grouped report: `Docs/researches/groups/group-001916-8c4eafeb0436_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-xgene-slimpro.c`
- Purpose: SMBus/I2C-over-mailbox driver for X-Gene SLIMpro firmware, supporting both OF mailbox channels and ACPI PCC mailbox transport.
- Important symbols/config: mailbox message encoding macros (`SLIMPRO_IIC_ENCODE_MSG`, buffer-address flags), DMA buffer use for block transfers, `MAILBOX_OP_TIMEOUT`, and protocol selectors (`SLIMPRO_IIC_SMB_PROTOCOL`, `SLIMPRO_IIC_I2C_PROTOCOL`).
- Dependencies: mailbox framework, PCC/ACPI shared memory, DMA mapping API, platform device/OF/ACPI discovery, and `i2c_algorithm.smbus_xfer`.
- Integration role: `probe()` acquires either a normal mailbox or PCC mailbox, sets DMA mask, initializes a SMBus-only adapter, and registers it; callbacks complete blocked or PCC-driven transactions.
- Risks: functionality is limited to SMBus-style operations and block I2C/SMBus transfers; correctness depends on firmware response format and mailbox completion behavior.
- Study notes: simple byte/word operations pack data directly into 3 dwords; block ops instead DMA-map `ctx->dma_buffer` and encode the buffer address into mailbox payload words.
