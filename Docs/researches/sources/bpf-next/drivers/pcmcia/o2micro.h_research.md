# Research: sources/bpf-next/drivers/pcmcia/o2micro.h

Source group: `group-002965-147d2fb7bf8e`
Grouped report: `Docs/researches/groups/group-002965-147d2fb7bf8e_research.md`

## `sources/bpf-next/drivers/pcmcia/o2micro.h`
Purpose: O2Micro bridge-specific register definitions plus inline tuning helpers for Yenta-based drivers. Important symbols: PCI config register macros (`O2_MUX_CONTROL`, reserved registers `0x94/0xD4`), ExCA extension registers (`O2_MODE_A`..`O2_MODE_E`), and inline functions `o2micro_override()` and `o2micro_restore_state()` that enable/disable read prefetch and write burst based on device IDs and the external `o2_speedup` policy string. Dependencies: expects `struct yenta_socket`, `config_readb/config_writeb`, PCI device IDs, and a global `o2_speedup` parameter from the surrounding driver. Integration role: chip-specific quirk/tuning layer for O2Micro CardBus bridges. Risks/study notes: performance tuning is intentionally device-conditional because some older bridges misbehave; this header contains executable logic, not just constants.
