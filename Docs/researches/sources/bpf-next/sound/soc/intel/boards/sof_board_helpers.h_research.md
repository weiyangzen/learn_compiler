# Research: sources/bpf-next/sound/soc/intel/boards/sof_board_helpers.h

Source group: `group-004361-e6c79afffce2`
Grouped report: `Docs/researches/groups/group-004361-e6c79afffce2_research.md`

## `sources/bpf-next/sound/soc/intel/boards/sof_board_helpers.h`
- Purpose: Shared quirk/bitfield definitions and `sof_card_private` contract for SOF Intel board helpers.
- Important symbols/config: Encodes SSP port fields, HDMI capture mask, HDMI count, BT-offload presence, link ordering (`SOF_LINK_ORDER`) and explicit BE IDs (`SOF_LINK_IDS`). `struct sof_card_private` bundles headset jack, HDMI state, detected codec/amp types, SSP assignments, dynamic link pointers, ordering overrides, and per-codec private unions.
- Dependencies/integration: Includes `sound/soc-acpi-intel-ssp-common.h` for codec enums and `sof_hdmi_common.h` for HDMI state.
- Risks/study notes: Bit allocations are core ABI between board ID tables and helper logic; a bad quirk value misbuilds the entire card. The unionized per-codec private state means board drivers must interpret only the matching branch.
