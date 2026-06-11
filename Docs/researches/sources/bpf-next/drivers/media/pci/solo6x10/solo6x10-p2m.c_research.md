# Research: sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-p2m.c

Source group: `group-002175-9199877a5cba`
Grouped report: `Docs/researches/groups/group-002175-9199877a5cba_research.md`

## `sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-p2m.c`
- Purpose: generic PCI-to-memory DMA engine for moving data between host buffers and SOLO SDRAM.
- Important symbols/config:
  - Module params `multi_p2m` and `desc_mode` enable multi-channel / descriptor mode on supported 6010 hardware.
  - `solo_p2m_dma()` maps a normal CPU buffer for DMA and delegates to `solo_p2m_dma_t()`.
  - `solo_p2m_dma_desc()` submits either a descriptor chain or a single descriptor sequence, waits on a completion, and reports timeout/error.
  - `solo_p2m_fill_desc()` encodes hardware descriptor fields (`cfg`, `ctrl`, addresses, repeat mode).
  - `solo_p2m_init()` configures P2M registers, enables P2M IRQs, and probes SDRAM size by DMA loopback tests.
- Dependencies/integration:
  - Used by audio, display capture, encoder header reads, and frame extraction.
  - Depends on register macros from `solo6x10-regs.h` and memory map macros from `solo6x10-offsets.h`.
- Risks:
  - Descriptor arrays are used with a 1-based convention (`desc[1]` is the first real item); callers must match that convention.
  - Timeout only returns `-EAGAIN` and increments `p2m_timeouts`; recovery is minimal.
  - `solo_p2m_error_isr()` marks all channels errored if `SOLO_PCI_ERR_P2M` or `_DESC` is seen.
- Study notes:
  - The manual fallback path exists because descriptor mode is not reliable on all chips.
  - `solo_reg_write()` flush behavior matters here because hardware programming is register-order sensitive.
