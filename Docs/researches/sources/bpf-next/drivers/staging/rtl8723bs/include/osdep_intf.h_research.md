# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/osdep_intf.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/osdep_intf.h`
- Purpose/role: OS-facing driver lifecycle and netdev hooks. It exposes device-object init/deinit, driver software init/free, thread/timer start-stop, IPS suspend/resume helpers, netdev registration, queue selection, and `netdev_open`.
- Risks/study: this is the seam between platform glue and common driver state; ordering across `rtw_init_drv_sw`, thread startup, `rtw_dev_unload`, and power transitions is likely fragile. Review with `osdep_service*_h` and power-control code when changing lifecycle sequencing.
