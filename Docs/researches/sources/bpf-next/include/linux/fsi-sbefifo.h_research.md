# Research: sources/bpf-next/include/linux/fsi-sbefifo.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fsi-sbefifo.h`
Purpose: SBEFIFO FSI client command interface.
Key symbols/config: command IDs for OCC SRAM/FFDC access, `SBEFIFO_MAX_FFDC_SIZE`, `sbefifo_submit()`, `sbefifo_parse_status()`.
Dependencies/integration: tied to `struct device` and big-endian `__be32` command/response words.
Risks/study notes: endian correctness matters here. `sbefifo_parse_status()` suggests protocol-specific data-length extraction; callers must not assume raw response length equals payload length.
