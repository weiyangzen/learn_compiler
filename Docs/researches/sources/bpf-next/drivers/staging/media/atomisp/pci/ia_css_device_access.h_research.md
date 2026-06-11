# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_device_access.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_device_access.h`
Declaration header for the device-access shim implemented above. It exposes 8/16/32/64-bit and bulk access plus init from `ia_css_hw_access_env`. The main study note is the API/implementation mismatch: 64-bit functions are declared as normal even though the visible implementation aborts.
