# Research: sources/bpf-next/include/linux/smc91x.h

Source group: `group-003812-1e35eff4f3e3`
Grouped report: `Docs/researches/groups/group-003812-1e35eff4f3e3_research.md`

## `sources/bpf-next/include/linux/smc91x.h`
- **Purpose:** Platform configuration header for the SMC91x Ethernet driver family.
- **Important symbols/configuration:** Bus-access capability flags `SMC91X_USE_8BIT/16BIT/32BIT`, `SMC91X_NOWAIT`, `SMC91X_IO_SHIFT_*`, `SMC91X_USE_DMA`, LED mode constants `RPC_LED_*`, and `struct smc91x_platdata` with access flags, LED configuration, and `pxa_u16_align4` quirk.
- **Dependencies:** None beyond basic types.
- **Integration role:** Lets platform code describe how the NIC is wired and what access modes/quirks the driver must honor.
- **Risks:** The comment explicitly says `SMC91X_USE_32BIT` alone is invalid; driver requires 8-bit or 16-bit support. Wrong IO shift or bus-width flags would make MMIO/PIO access incorrect. `pxa_u16_align4` documents a platform-specific write bug workaround.
- **Study notes:** This is compact board-data surface area; the flags are the real content.
