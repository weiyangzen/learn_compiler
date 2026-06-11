# Research: sources/bpf-next/drivers/usb/chipidea/ci_hdrc_usb2.c

Source group: `group-003400-8f4f75bacc63`
Grouped report: `Docs/researches/groups/group-003400-8f4f75bacc63_research.md`

## `sources/bpf-next/drivers/usb/chipidea/ci_hdrc_usb2.c`
- Purpose: generic OF glue for simple ChipIdea USB2 platform devices.
- Important symbols: `struct ci_hdrc_usb2_priv`, default/Zynq/Zevio `ci_hdrc_platform_data`, OF match table, `ci_hdrc_usb2_probe()/remove()`.
- Dependencies/integration: enables an optional clock, copies match-specific platform data, sets `name`, and instantiates the generic `ci_hdrc` child.
- Risks/study notes: this is the minimal glue path, useful as a reference for how little the generic core requires. Platform data is copied and overridden in-place, so later consumers see a concrete per-device structure.
