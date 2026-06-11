# Research: sources/bpf-next/drivers/misc/mei/pci-txe.c

Source group: `group-002308-daba3d22370e`
Grouped report: `Docs/researches/groups/group-002308-daba3d22370e_research.md`

## `sources/bpf-next/drivers/misc/mei/pci-txe.c`
- Purpose: PCI MEI transport for Intel TXE devices (Baytrail/Cherrytrail).
- Important symbols: `mei_txe_probe()`, TXE PM-domain hooks, runtime PM using `mei_txe_aliveness_set_sync()`, system sleep suspend/resume IRQ teardown/reinstall.
- Dependencies: MEI core header plus TXE-specific backend `hw-txe.h`; PCI, PM domain, runtime PM, threaded IRQs.
- Integration role: initializes TXE-specific `mei_device`, maps multiple BARs (`SEC_BAR`, `BRIDGE_BAR`), registers with MEI core, clears spurious interrupts, starts link, and overrides runtime PM to use TXE-native low-power states rather than PCI D-states.
- Hardware details: DMA mask prefers 36-bit then 32-bit; MSI is opportunistic; with MSI the quick handler is omitted and only the threaded handler is used.
- Risks: runtime suspend intentionally keeps IRQ enabled because the device remains in D0; PM callbacks schedule `reset_work` on non-`-EAGAIN` failures; teardown must not race with pending work or interrupts.
- Study notes: structurally similar to `pci-me.c`, but the power-management semantics differ materially because TXE uses an “aliveness” handshake instead of ME power gating.
