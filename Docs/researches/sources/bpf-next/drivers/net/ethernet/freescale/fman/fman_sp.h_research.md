# Research: sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_sp.h

Source group: `group-002456-cce96acdc367`
Grouped report: `Docs/researches/groups/group-002456-cce96acdc367_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_sp.h`
Purpose: declarations/constants for the shared buffer-prefix helpers. Important symbols: `ILLEGAL_BASE` sentinel, default alignment `DFLT_FM_SP_BUFFER_PREFIX_CONTEXT_DATA_ALIGN`, hardware bit-shift macros reused by port code, and the small data structs `fman_sp_int_context_data_copy`, `fman_sp_buf_margins`, `fman_sp_buffer_offsets`. Dependencies/integration: included by `fman_port.c` and `fman_sp.c`; the structs bridge high-level buffer-prefix requests and low-level BMI register fields. Risks/study notes: comments encode hardware constraints like 16-byte divisibility, but enforcement largely happens in calling code.
