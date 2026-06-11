# Research: sources/bpf-next/drivers/i2c/busses/i2c-qup.c

Source group: `group-001913-655e0b181407`
Grouped report: `Docs/researches/groups/group-001913-655e0b181407_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-qup.c`
- Purpose: Qualcomm QUP I2C controller driver covering both legacy v1 tagged-FIFO format and v2 tagged block/FIFO/BAM DMA modes, with runtime PM and optional DMA/BAM acceleration.
- Important symbols/config: `struct qup_i2c_dev` tracks FIFO sizes, clock divisors, timeout math, DMA/BAM descriptors, and a reusable `qup_i2c_block` state machine; v1 uses pairwise tagged words (`QUP_TAG_START/DATA/STOP/REC`), while v2 builds explicit tag streams (`QUP_TAG_V2_*`) and can split long messages into 254/256-byte sub-blocks; probe decides v1 vs v2 from compat string, derives block/fifo sizes from `QUP_IO_MODE`, computes `clk_ctl`, and optionally acquires DMA plus ICC.
- Dependencies/integration/risks: integrates with DMAengine, interconnect voting, ACPI/OF properties, and runtime clock gating; risky areas are the many mode switches (FIFO/block/BAM), SMBus block-read special handling via `I2C_M_RECV_LEN`, manual tag packing/unpacking, and cleanup after DMA errors where flush/state transitions are necessary to drain residual hardware state.
