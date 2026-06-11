# Research: sources/bpf-next/drivers/net/ethernet/altera/altera_msgdma.h

Source group: `group-002383-4a9fb90dce08`
Grouped report: `Docs/researches/groups/group-002383-4a9fb90dce08_research.md`

## `sources/bpf-next/drivers/net/ethernet/altera/altera_msgdma.h`
- Public prototype header for the mSGDMA backend.
- Important symbols: function declarations for reset, IRQ control, RX/TX submission/completion, init/uninit, and `msgdma_start_rxdma()`.
- Dependencies: `struct altera_tse_private` and `struct tse_buffer` from shared headers included by users.
- Integration role: abstracts the mSGDMA backend behind a common function surface used by the main driver.
- Risks/study notes: interface symmetry with SGDMA is deliberate; missing state definitions here means the real contract lives in the main TSE private struct.
