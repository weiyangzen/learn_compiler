# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid-4-7.c

Source group: `group-002194-9cdf68ff8e96`
Grouped report: `Docs/researches/groups/group-002194-9cdf68ff8e96_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid-4-7.c`
Purpose: CSID hardware-ops for gen1 revision 4.7.

Important symbols/configuration: Largely mirrors 4.1 but with shifted register layout and extra handling for `MEDIA_BUS_FMT_*_2X8_PADHI_LE`; when sink/source code pair requests packed 10-bit output, `csid_configure_stream()` sets `RDI_MODE_PLAIN_PACKING`, `PLAIN_FORMAT_16`, and LSB alignment.

Dependencies/integration: Same generic CSID hooks as 4.1; relies on `csid_src_pad_code()` in the common layer to expose packed source alternatives.

Risks: Packed-format behavior depends on exact sink/source code combination; format mismatch could silently fall back to raw dump mode. Like 4.1, configuration is centered on VC0.

Study notes: The notable delta versus 4.1 is output packing support, not graph/control structure.
