# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn32.c

Source group: `group-001449-0f7a1e675dc7`
Grouped report: `Docs/researches/groups/group-001449-0f7a1e675dc7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn32.c`
- Purpose: full DCN3.2 backend implementing register-table initialization, reset/boot sequencing, memory-window programming, mailbox/GPINT access, diagnostics, inbox0 helpers, and subVP scratch-address save logic.
- Important symbols/configuration: `dmub_srv_dcn32_regs_init()` fills a mutable register table from `dc_context->dcn_reg_offsets`; reset path sends `DMUB_GPINT__STOP_FW`, waits for `SCRATCH7` response and `PWAIT_MODE_STATUS`, then clears region enables and mailbox pointers. `backdoor_load*`, `setup_windows`, and `configure_dmub_in_system_memory()` program CW/region windows and TMR address mode. Scratch14 carries boot options; scratch17 is inbox0 ACK; scratch9/11/12/13/18/19/20/22/23 are used for double-buffered surface address handoff.
- Dependencies/integration/risk/study notes: depends heavily on `dmub_reg.h` macros, `dmub_srv` function tables, DC display types, and generated `dcn_3_2_0_*` headers; selected by `dmub_srv_hw_setup()` for DCN32/321. Key risks: long polling loops with debugger break on timeout, intentional lockless outbox access, ignored parameters (`cw2`, `region6`) in `setup_windows`, and heavy scratch-register repurposing that requires firmware/driver agreement.
