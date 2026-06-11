# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/if_defs.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/if_defs.h`
Very small input-formatter request code header. `HIVE_IF_FRAME_REQUEST`, `HIVE_IF_LINES_REQUEST`, and `HIVE_IF_VECTORS_REQUEST` look like fixed protocol tokens for IF interactions. No functions; pure hardware/protocol constants. ABI risk is low but any change breaks firmware/register contracts.
