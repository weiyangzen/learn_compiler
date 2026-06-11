# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid-gen2.h

Source group: `group-002194-9cdf68ff8e96`
Grouped report: `Docs/researches/groups/group-002194-9cdf68ff8e96_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid-gen2.h`
Purpose: Gen2 CSID decode/encode/plain-format constants.

Important symbols/configuration: Adds broader `DECODE_FORMAT_*` coverage including 16/20-bit and `PAYLOAD_ONLY`, plus `ENCODE_FORMAT_RAW_*` and `PLAIN_FORMAT_PLAIN32`.

Dependencies/integration: Used by gen2/gen3/gen2-derived CSID implementations and common format tables.

Risks: Macro-only ABI header.

Study notes: `DECODE_FORMAT_PAYLOAD_ONLY` is especially important because several RDI implementations use it instead of sensor-specific decode formats for raw dump paths.
