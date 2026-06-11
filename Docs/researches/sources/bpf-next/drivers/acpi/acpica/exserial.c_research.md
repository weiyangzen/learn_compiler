# Research: sources/bpf-next/drivers/acpi/acpica/exserial.c

Source group: `group-001024-cc18feaa9766`
Grouped report: `Docs/researches/groups/group-001024-cc18feaa9766_research.md`

## `sources/bpf-next/drivers/acpi/acpica/exserial.c`
- Purpose: implements field I/O for GPIO and serial-bus-backed fields (SMBus, IPMI, GSBus, Platform RT, Fixed Hardware).
- Important symbols/config: read/write paths encode bus protocol in the upper 16 bits of `function`; buffer sizing uses fixed constants or `acpi_ex_get_protocol_buffer_length`, and GSBus rejects direct reads for `AML_FIELD_ATTRIB_RAW_PROCESS_BYTES`.
- Dependencies/integration: called from generic field write/read machinery after field objects are prepared; actual transport is delegated to `acpi_ex_access_region` under optional global-lock protection.
- Risks/study notes: write paths require source buffers or integers depending on space; return data is often bidirectional through the same buffer. Header bytes (`Status`, `Length`) are part of the ABI-visible transfer buffer contract.
