# Research: sources/bpf-next/drivers/char/xilinx_hwicap/fifo_icap.h

Source group: `group-001090-a4c3646ec872`
Grouped report: `Docs/researches/groups/group-001090-a4c3646ec872_research.md`

## `sources/bpf-next/drivers/char/xilinx_hwicap/fifo_icap.h`
- Purpose: public interface for the FIFO-based HWICAP backend.
- Important symbols/config: declares configuration read/write, status, reset, and FIFO flush entry points.
- Dependencies/integration: included by the top-level HWICAP driver to populate `fifo_icap_config`.
- Risks/study notes: like the buffer backend, the ABI is in words, not bytes.
