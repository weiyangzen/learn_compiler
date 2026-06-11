# Research: sources/bpf-next/include/media/v4l2-mediabus.h

Source group: `group-003828-587113e91beb`
Grouped report: `Docs/researches/groups/group-003828-587113e91beb_research.md`

## `sources/bpf-next/include/media/v4l2-mediabus.h`
- Purpose/integration: media-bus configuration types and lightweight format conversion helpers between media-bus frame formats and V4L2 pixel formats.
- Key symbols/deps: flag definitions encode parallel and serial bus polarities/modes; `v4l2_mbus_config_{parallel,mipi_csi1,mipi_csi2}` and `v4l2_mbus_config` represent negotiated bus wiring; `enum v4l2_mbus_type` distinguishes parallel, BT.656, CSI-1/2, CCP2, and DPI. Depends on UAPI `linux/v4l2-mediabus.h` and `bitops.h`.
- Risks/study notes: the header itself warns the flag model allows contradictory bits unless callers enforce “exactly one flag per state group”; this is an important semantic hazard. CSI-2 C-PHY line order and lane polarity arrays are indexed by physical lane order, so off-by-one mistakes are easy around the clock lane slot.
