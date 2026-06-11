# Research: sources/bpf-next/drivers/media/pci/solo6x10/solo6x10.h

Source group: `group-002175-9199877a5cba`
Grouped report: `Docs/researches/groups/group-002175-9199877a5cba_research.md`

## `sources/bpf-next/drivers/media/pci/solo6x10/solo6x10.h`
- Purpose: master header for SOLO6x10 device identity, shared structs, subsystem interfaces, and small MMIO helpers.
- Important symbols/config:
  - PCI IDs for Softlogic/Bluecherry variants and `SOLO_DEV_6010` / `SOLO_DEV_6110`.
  - Global constants for channel count, I2C adapters, encoder modes, motion-grid sizing, custom V4L2 CIDs, and default QP.
  - Core structs:
    - `struct solo_p2m_desc` / `struct solo_p2m_dev` for DMA.
    - `struct solo_vb2_buf` for queued video buffers.
    - `struct solo_enc_dev` for per-channel encoder nodes.
    - `struct solo_dev` as the global device object holding all subsystem state.
  - Inline helpers `solo_reg_read()`, `solo_reg_write()`, `solo_irq_on()`, `solo_irq_off()`.
- Dependencies/integration:
  - Central include for all SOLO sources; pulls in V4L2, PCI, I2C, GPIO, ALSA-related forward usage, and register definitions.
- Risks:
  - `struct solo_dev` is large and highly shared; lock discipline is distributed across many files.
  - The public prototypes expose many cross-subsystem entry points, so ordering and lifetime assumptions matter.
- Study notes:
  - `solo_reg_write()` forces a PCI config read afterward, acting as a posted-write flush.
  - `CHK_FLAGS(v, flags)` checks “all bits set,” not “any bit set.”
