# Research: sources/bpf-next/drivers/net/ethernet/mscc/ocelot_qs.h

Source group: `group-002599-37462a21dcdc`
Grouped report: `Docs/researches/groups/group-002599-37462a21dcdc_research.md`

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_qs.h`
- Purpose: register/mask definitions for queue-system extraction/injection groups and FIFO status words.
- Important symbols/config: extraction sentinels (`XTR_EOF_*`, `XTR_PRUNED`, `XTR_ABORT`, `XTR_ESCAPE`, `XTR_NOT_READY`), `XTR_VALID_BYTES()`, and QS register field macros for XTR/INJ group config, status, and errors.
- Dependencies/integration: included by FDMA code and likely non-DMA injection/extraction code elsewhere in the driver family.
- Risks/study notes: the header begins with `TODO handle BE`, so endianness assumptions are explicitly unresolved in this subset.
