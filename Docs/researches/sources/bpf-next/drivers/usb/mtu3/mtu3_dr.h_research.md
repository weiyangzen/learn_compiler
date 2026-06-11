# Research: sources/bpf-next/drivers/usb/mtu3/mtu3_dr.h

Source group: `group-003445-66b9937aaa37`
Grouped report: `Docs/researches/groups/group-003445-66b9937aaa37_research.md`

## `sources/bpf-next/drivers/usb/mtu3/mtu3_dr.h`
- Purpose: compile-time interface boundary between platform code and optional host/gadget/dual-role subfeatures.
- Important symbols: declarations for host init/suspend/resume, gadget init/suspend/resume, OTG switch setup, mode switch, VBUS control, and force-mode control; inactive configurations get inline stubs.
- Dependencies/integration: lets `mtu3_plat.c` and other shared code call feature hooks without scattering `#ifdef`s.
- Risks/study notes: behavior depends strongly on Kconfig; stubbed returns can make unsupported roles appear operational at call sites unless the caller already validated mode.
