# Research: sources/bpf-next/drivers/media/platform/ti/davinci/vpif.h

Source group: `group-002219-8dc8ac96fcd6`
Grouped report: `Docs/researches/groups/group-002219-8dc8ac96fcd6_research.md`

## `sources/bpf-next/drivers/media/platform/ti/davinci/vpif.h`
- Purpose: shared VPIF register map, bit definitions, inline register helpers, mode/timing structs, and exported function declarations for capture/display drivers.
- Important symbols: register offsets for all four channels, interrupt/control bit positions, inline helpers such as `enable_channel*()`, `channel*_intr_enable()`, `ch*_set_video_buf_addr*()`, `vpif_intr_status()`, and data structs `vpif_channel_config_params`, `vpif_params`, `vpif_vbi_params`, `vpif_video_params`.
- Dependencies: `vpif_base` and `vpif_lock` globals from `vpif.c`, media `vpif_types.h`, and standard kernel/V4L2 headers.
- Integration role: defines the hardware-facing ABI used everywhere in the DaVinci VPIF subtree.
- Risks: many helpers directly twiddle registers with minimal validation; global `vpif_base` makes all consumers rely on a single mapped instance; several comments and mode semantics are legacy and easy to misread.
- Study notes: the address-setting helpers encode the hardware’s planar/interleaved buffer expectations; pair them with the offset calculators in capture/display code.
