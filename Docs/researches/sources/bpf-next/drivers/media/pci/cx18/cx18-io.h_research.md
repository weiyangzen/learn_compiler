# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-io.h

Source group: `group-002158-ea3e8b191a4b`
Grouped report: `Docs/researches/groups/group-002158-ea3e8b191a4b_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-io.h`
- Purpose: inline MMIO abstraction layer for raw and normal reads/writes, with readback/retry semantics for write reliability.
- Important API: `cx18_raw_*` access paged memory without byteswapping; `cx18_*` wrappers use normal I/O accessors and retry failed writes up to `CX18_MAX_MMIO_WR_RETRIES`; `cx18_writel_expect()` adds masked expected-value validation; higher-level `cx18_write_reg`/`cx18_read_reg` and `cx18_write_enc`/`cx18_read_enc` target register vs encoder-memory regions.
- Dependencies/integration: every hardware-facing source includes this; reliability policy around MMIO is centralized here.
- Risks/study notes: readbacks are used as correctness checks, not ordering barriers; callers must choose raw vs normal access correctly depending on firmware memory endianness expectations.
