# Research: sources/bpf-next/drivers/video/fbdev/nvidia/nv_of.c

Source group: `group-003489-6908c2cf5a43`
Grouped report: `Docs/researches/groups/group-003489-6908c2cf5a43_research.md`

## `sources/bpf-next/drivers/video/fbdev/nvidia/nv_of.c`
- Purpose: Open Firmware EDID retrieval fallback for NVIDIA outputs.
- Important symbols: `nvidia_probe_of_connector()`, property name search list `propnames[]`, head-selection logic for `par->twoHeads`.
- Dependencies: OF node traversal (`pci_device_to_OF_node`, `for_each_child_of_node`, `of_get_property`), `EDID_LENGTH`, `kmemdup`, and `struct nvidia_par`.
- Integration role: called after I2C probing fails in `NVCommonSetup()`. It allows display detection on OF-based systems without working DDC access.
- Risks: connector selection relies on child node names ending in `A`/`B`; only fixed-size `EDID_LENGTH` copies are made; return values are coarse `0/-1`.
- Study notes: this file is intentionally narrow; it only supplies raw EDID bytes and leaves parsing/policy to `NVCommonSetup()`.
