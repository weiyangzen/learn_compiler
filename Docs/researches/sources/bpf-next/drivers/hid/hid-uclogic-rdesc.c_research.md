# Research: sources/bpf-next/drivers/hid/hid-uclogic-rdesc.c

Source group: `group-001867-055fb9bb1f49`
Grouped report: `Docs/researches/groups/group-001867-055fb9bb1f49_research.md`

## `sources/bpf-next/drivers/hid/hid-uclogic-rdesc.c`
Purpose: repository of fixed and templated HID report descriptors for many UC-Logic-family devices, plus the template application routine.

Important symbols/configuration: many `uclogic_rdesc_*_arr` blobs replace broken original descriptors; template families include `uclogic_rdesc_v1_pen_template_arr`, `uclogic_rdesc_v2_pen_template_arr`, UGEE v2 pen/frame/battery templates, and XP-Pen Pro variants; `uclogic_ugee_v2_probe_arr` contains the magic interrupt payload used during bring-up; `uclogic_rdesc_template_apply()` walks a copied template buffer and replaces `UCLOGIC_RDESC_PEN_PH_HEAD` or `UCLOGIC_RDESC_FRAME_PH_BTN_HEAD` markers with numeric parameters.

Dependencies/integration: all descriptor-generation logic in `hid-uclogic-params.c` depends on these arrays and sizes; exported under `EXPORT_SYMBOL_IF_KUNIT` for tests.

Risks: descriptor blobs are static protocol artifacts with little runtime validation; template substitution writes 32-bit values directly over marker bytes, so template construction must keep placeholder widths exact; many descriptors are specialized by observed hardware behavior and can drift from firmware reality. Study notes: this file is the device ABI catalog for UC-Logic support.
