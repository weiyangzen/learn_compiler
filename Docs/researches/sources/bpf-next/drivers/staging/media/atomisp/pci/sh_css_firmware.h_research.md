# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_firmware.h

Source group: `group-003331-63423a627ec2`
Grouped report: `Docs/researches/groups/group-003331-63423a627ec2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_firmware.h`
Public firmware-loader interface and ABI header for the userspace-supplied firmware package header `struct sh_css_fw_bi_file_h`; it exports firmware globals and lifecycle helpers such as `sh_css_load_firmware()`, `sh_css_unload_firmware()`, and `sh_css_load_blob()`. Its integration role is small but critical: other host code relies on these globals as the authoritative loaded-firmware description.
