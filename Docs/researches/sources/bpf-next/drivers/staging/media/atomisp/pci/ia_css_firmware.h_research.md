# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_firmware.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_firmware.h`
Firmware package/load API. It introduces `struct ia_css_fw` and `ia_css_load_firmware()`/`ia_css_unload_firmware()`, with `struct device` and `ia_css_env` dependencies. The key lifecycle risk is that unload is only valid after CSS has been uninitialized.
