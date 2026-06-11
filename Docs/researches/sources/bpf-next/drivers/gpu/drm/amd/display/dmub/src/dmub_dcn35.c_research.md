# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn35.c

Source group: `group-001449-0f7a1e675dc7`
Grouped report: `Docs/researches/groups/group-001449-0f7a1e675dc7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn35.c`
- Purpose: DCN3.5 backend, broadly similar to DCN3.2 but extended for DPia/USB4/power options, region6 programming, pre-OS firmware info, and hardware-power-up probing.
- Important symbols/configuration: `dmub_srv_dcn35_regs_init()` builds runtime offsets; reset path additionally waits for GPINT ACK before STOP_FW response; `reset_release()` ungates clocks via `DMU_CLK_CNTL`; boot options in scratch14 pack many `dmub_srv_hw_params` flags; `get_preos_fw_info()` inspects scratch and CW5 to recover VBIOS-loaded firmware metadata; `is_hw_powered_up()` checks `dal_fw`, `hw_power_init_done`, and `mailbox_rdy`.
- Dependencies/integration/risk/study notes: selected for DCN35/351/36 with alternate init functions; relies on `dmub_dcn35_get_fw_boot_option()` to preserve firmware-programmed bootcrc bits. Risks include commented-out `soc_fb_info` override in FB base calculation, TODO around `DMCUB_MEM_UNIT_ID`, and duplicated logic with DCN42 that could drift.
