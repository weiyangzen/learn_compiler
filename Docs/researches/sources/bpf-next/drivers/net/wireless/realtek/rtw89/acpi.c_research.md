# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/acpi.c

Source group: `group-002888-9f1f16b515c0`
Grouped report: `Docs/researches/groups/group-002888-9f1f16b515c0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/acpi.c`
- Purpose: ACPI policy ingestion for `rtw89`, including DSM evaluation, RTAG parsing, and substantial SAR/geo-SAR normalization and table recognition logic.
- Important symbols: generic object flattener `rtw89_acpi_traversal_object()`, DSM evaluators for scalar and policy-buffer outputs, `rtw89_acpi_evaluate_rtag()`, SAR subband converters, normalization helpers for HP/RT formats, recognition table `rtw89_acpi_sar_recs[]`, and top-level `rtw89_acpi_evaluate_sar()`.
- Dependencies: Linux ACPI/UUID APIs, many packed ACPI-policy structs from unseen `acpi.h`, debug/hex-dump helpers, and rtw89 SAR/regulatory enums and structures.
- Integration role: translates firmware/platform ACPI data into internal SAR tables and policy structures used by regulatory/power subsystems, including dynamic indicator support.
- Risks: this file is highly ABI-sensitive to OEM ACPI buffer formats and signatures; many branches reject unexpected object types, lengths, signatures, or table IDs. Dynamic SAR indicator logic also silently falls back to table 0 on invalid selector values.
- Study notes: there are two layers of parsing: generic ACPI object flattening for named methods like `RTAG`/static SAR methods, and DSM-specific typed parsing for policy buffers. The SAR recognition path is the densest part and is worth tracing separately from the simpler DSM helpers.
