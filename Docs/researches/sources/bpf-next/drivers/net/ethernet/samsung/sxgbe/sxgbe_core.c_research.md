# Research: sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_core.c

Source group: `group-002634-11f2744ff1c7`
Grouped report: `Docs/researches/groups/group-002634-11f2744ff1c7_research.md`

## `sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_core.c`
- Purpose: MAC/core-register operations implementation for SXGBE.
- Important symbols: `sxgbe_core_init()`, MAC address accessors, TX/RX enable toggles, EEE/LPI helpers, RX checksum toggles, RX queue enable/disable, and exported ops accessor `sxgbe_get_core_ops()`.
- Dependencies: `sxgbe_common.h` for the ops table and `sxgbe_reg.h` for register offsets/bit definitions.
- Integration role: provides the `sxgbe_core_ops` vtable consumed by higher-level driver code to initialize MAC state, manipulate link-speed/EEE modes, and control core RX/TX behavior.
- Risks: `sxgbe_core_enable_rxqueue()` / `sxgbe_core_disable_rxqueue()` clear a shifted mask but then OR an unshifted enable/disable value, which looks suspicious for per-queue programming; `dump_regs()` and `pmt()` are stubs, so advertised hooks may not do useful work.
- Study notes: this file is register programming only; look here when tracing how abstract ops in `sxgbe_priv_data->hw->mac` map to MMIO writes.
