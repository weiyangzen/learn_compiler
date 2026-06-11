# Research: sources/bpf-next/drivers/char/xilinx_hwicap/buffer_icap.h

Source group: `group-001090-a4c3646ec872`
Grouped report: `Docs/researches/groups/group-001090-a4c3646ec872_research.md`

## `sources/bpf-next/drivers/char/xilinx_hwicap/buffer_icap.h`
- Purpose: public interface for the BRAM-buffered HWICAP backend.
- Important symbols/config: declares `buffer_icap_set_configuration()`, `buffer_icap_get_configuration()`, `buffer_icap_get_status()`, `buffer_icap_reset()`.
- Dependencies/integration: includes `xilinx_hwicap.h` for `struct hwicap_drvdata`; this header is the contract consumed by `xilinx_hwicap.c`.
- Risks/study notes: API is word-oriented (`u32 *data`, size in words), so callers must handle byte/word packing correctly.
