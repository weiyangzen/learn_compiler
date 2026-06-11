# Research: sources/bpf-next/include/trace/events/spi-mem.h

Source group: `group-003859-89e195dde62e`
Grouped report: `Docs/researches/groups/group-003859-89e195dde62e_research.md`

## `sources/bpf-next/include/trace/events/spi-mem.h`
- Purpose: traces high-level SPI memory operations, capturing opcode/address/dummy phases at start and inbound data at completion.
- Important symbols/configuration: `TRACE_SYSTEM_VAR spi_mem` avoids hyphen issues; `spi_mem_start_op` serializes command, address bytes, and dummy cycles into a dynamic `op` buffer and captures up to 64 outbound data bytes, bus widths, DTR flags, data length, and effective max frequency; `spi_mem_stop_op` captures up to 64 inbound bytes.
- Dependencies/integration/risk/study notes: depends on `struct spi_mem_op` semantics including `cmd`, `addr`, `dummy`, and `data` substructures. The capped payload copies keep trace size bounded, so full transfers larger than 64 bytes are only partially visible.
