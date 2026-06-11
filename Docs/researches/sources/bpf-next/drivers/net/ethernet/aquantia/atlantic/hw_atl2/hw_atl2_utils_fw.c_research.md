# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl2/hw_atl2_utils_fw.c

Source group: `group-002394-7bc895729dee`
Grouped report: `Docs/researches/groups/group-002394-7bc895729dee_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl2/hw_atl2_utils_fw.c`
Purpose/symbols: Implements `aq_a2_fw_ops` on top of the ATL2 shared-buffer ABI, including init/deinit, link state/speed/EEE/flow-control/WoL/downshift handling, stats accumulation, version parsing, and ART capability reads.
Dependencies/integration: Uses LLH shared-buffer primitives plus the schema in `hw_atl2_utils.h`; this is the firmware-side peer of `hw_atl2.c` and the selected ops table from `hw_atl2_utils.c`.
Risks/study notes: The alignment-checking macros are valuable because they document which fields are safe for atomic access; coherent reads require `hw_atl2_shared_buffer_read_safe()`, but some multi-field status reads still assemble state from separate atomic reads, and WoL writes only the leading `wake_on_lan` portion of `sleep_proxy`, which is subtle but intentional-looking.
