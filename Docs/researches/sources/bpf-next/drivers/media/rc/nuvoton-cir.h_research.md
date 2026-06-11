# Research: sources/bpf-next/drivers/media/rc/nuvoton-cir.h

Source group: `group-002233-ed6df311584e`
Grouped report: `Docs/researches/groups/group-002233-ed6df311584e_research.md`

## `sources/bpf-next/drivers/media/rc/nuvoton-cir.h`
- Purpose: shared hardware definition header for the Nuvoton Super-I/O CIR driver; it centralizes device state, chip IDs, register offsets, bitfields, FIFO encoding, timing constants, and wakeup-related limits.
- Important symbols: `NVT_DRIVER_NAME`, `debug` plus `nvt_dbg*` macros, `enum nvt_chip_ver`, `struct nvt_chip`, and `struct nvt_dev` holding `rc_dev`, spinlock, RX buffer, config-register I/O ports, CIR/WAKE base addresses, IRQ, chip IDs, and carrier.
- Hardware/configuration model: most behavior is compile-time-selected via macros such as `CIR_IRCON_SAMPLE_PERIOD_SEL`, `CIR_FIFOCON_TX_TRIGGER_LEV`, `CIR_FIFOCON_RX_TRIGGER_LEV`, and `CIR_WAKE_FIFOCON_RX_TRIGGER_LEV`; comments explicitly mark these as future runtime options.
- Dependencies/integration: relies on `rc-core` concepts like `struct rc_dev`, `IR_DEFAULT_TIMEOUT`, and duration sampling assumptions; the corresponding `.c` driver will use these definitions to talk to both normal CIR and CIR wake blocks plus Super-I/O extended-function registers.
- Risks: many timing and FIFO thresholds are hard-coded, so behavior depends on one selected sample period; wake matching is constrained by `WAKEUP_MAX_SIZE`/`CIR_WAKE_FIFO_CMP_BYTES`; macros encode chip wiring assumptions (`CR_EFIR` vs `CR_EFIR2`, pin mux masks) that are board-specific.
- Study notes: focus on the two register banks (`CIR_*` and `CIR_WAKE_*`), the FIFO byte format (`BUF_PULSE_BIT`, `BUF_LEN_MASK`), and how `SAMPLE_PERIOD` is derived from the selected `CIR_IRCON_SAMPLE_PERIOD_SEL`.
