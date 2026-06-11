# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid-gen1.h

Source group: `group-002194-9cdf68ff8e96`
Grouped report: `Docs/researches/groups/group-002194-9cdf68ff8e96_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid-gen1.h`
Purpose: Gen1 CSID decode/packing constants.

Important symbols/configuration: Enumerates `DECODE_FORMAT_*` values for uncompressed and DPCM inputs and plain-format selectors `PLAIN_FORMAT_PLAIN8`/`PLAIN_FORMAT_PLAIN16`.

Dependencies/integration: Used by gen1 CSID revision files and common format tables.

Risks: Pure macro header; misuse would manifest as wrong hardware packing/decode mode.

Study notes: Needed to interpret `decode_format` fields in `formats_4_1`/`formats_4_7` and packed-output conditionals in `camss-csid-4-7.c`.
