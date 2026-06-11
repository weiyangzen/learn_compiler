# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn32/dcn32_hubp.h

Source group: `group-001425-57f6994174d6`
Grouped report: `Docs/researches/groups/group-001425-57f6994174d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn32/dcn32_hubp.h`
Purpose: DCN3.2 HUBP header extending the DCN3.1 field list and declaring the new memory-management/cursor helpers.

Important symbols/configuration: `HUBP_MASK_SH_LIST_DCN32` appends MALL config, VMPG config, and UCLK pstate force fields to `HUBP_MASK_SH_LIST_DCN31`. Prototypes declare `hubp32_update_force_pstate_disallow`, `hubp32_update_force_cursor_pstate_disallow`, `hubp32_update_mall_sel`, `hubp32_prepare_subvp_buffering`, `hubp32_phantom_hubp_post_enable`, `hubp32_cursor_set_attributes`, `hubp32_init`, and `hubp32_construct`.

Dependencies/integration: Includes up through `dcn31_hubp.h`, reflecting incremental inheritance. This header is the schema support for the DCN3.2 register writes in the `.c` file.

Risks/study notes: The additions are tightly tied to new memory hierarchy features. Any consumer using `dcn32_hubp_funcs` without matching mask/shift population will misprogram pstate/MALL behavior.
