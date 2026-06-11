# Research: sources/bpf-next/drivers/net/ethernet/sfc/fw_formats.h

Source group: `group-002641-bc146a1b4646`
Grouped report: `Docs/researches/groups/group-002641-bc146a1b4646_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/fw_formats.h`
Pure format-description header for firmware image scanning/recognition: reflash headers/trailers, SmartNIC image headers, and SmartNIC bundle headers with explicit magic/version/offset constants. Its visible purpose is to support byte-by-byte recognition and checksum-field validation without depending on unavailable internal source-of-truth headers. There are no helpers here, only offsets and constants intended for parser code elsewhere. Risk is maintenance drift: all semantics are hard-coded numeric layouts, so any firmware packaging change must be reflected exactly here.
