# Research: sources/bpf-next/include/uapi/linux/wmi.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/wmi.h`
Purpose: ioctl ABI for ACPI-WMI passthrough, especially Dell SMBIOS/WMI calls. Important symbols are `WMI_IOC`, `struct wmi_ioctl_buffer`, `calling_interface_buffer`, `dell_wmi_extensions`, `dell_wmi_smbios_buffer`, whitelisted class/select/token constants, and `DELL_WMI_SMBIOS_CMD`. Dependencies: `linux/ioctl.h`, `linux/types.h`; integration role is vendor firmware mediation through the WMI bus. Risks: packed/volatile fields reflect firmware side effects; only whitelisted operations are intended.
