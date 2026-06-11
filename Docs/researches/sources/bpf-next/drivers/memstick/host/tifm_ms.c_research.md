# Research: sources/bpf-next/drivers/memstick/host/tifm_ms.c

Source group: `group-002278-4edd9e645502`
Grouped report: `Docs/researches/groups/group-002278-4edd9e645502_research.md`

## `sources/bpf-next/drivers/memstick/host/tifm_ms.c`
- Purpose: TI FlashMedia host driver; services memstick requests through TI socket registers with either DMA or FIFO PIO.
- Key symbols/deps/integration: socket status/system bit definitions, per-host state (`struct tifm_ms`), FIFO read/write helpers, command issue/complete path, interrupt handlers (`tifm_ms_data_event`, `tifm_ms_card_event`), tasklet submission, and simple power/interface parameter handling; integrates through the `tifm` socket abstraction and exports PAR4 when supported.
- Risks/study notes: DMA is only used for long-data power-of-two sizes; timeout handling ejects the card, so failures are escalated aggressively; `mode_mask` is the key knob for serial vs parallel signaling behavior.
