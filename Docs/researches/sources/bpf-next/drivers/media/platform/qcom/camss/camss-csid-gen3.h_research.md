# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid-gen3.h

Source group: `group-002194-9cdf68ff8e96`
Grouped report: `Docs/researches/groups/group-002194-9cdf68ff8e96_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid-gen3.h`
Purpose: Gen3 CSID decode/plain-format constants.

Important symbols/configuration: Defines uncompressed 8/10/12/14/16/20/24-bit decode values and `DECODE_FORMAT_PAYLOAD_ONLY`, plus plain 8/16/32 selectors.

Dependencies/integration: Used by gen3 CSID implementations and shared format tables when programming RDI decode modes.

Risks: None beyond macro misuse.

Study notes: Smaller than gen2 because the visible gen3 code does not expose encode-format/testgen-specific constants here.
