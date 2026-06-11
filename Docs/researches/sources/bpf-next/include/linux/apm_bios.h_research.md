# Research: sources/bpf-next/include/linux/apm_bios.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/apm_bios.h`
- Purpose: kernel-side APM BIOS definitions layered on top of the UAPI header, including GDT selectors, BIOS flags, persistent `apm_info`, and function codes.
- Important symbols: segment selectors `APM_CS`/`APM_DS`; `struct apm_info`; `APM_FUNC_*` command constants; `APM_DEVICE_BALL` chooses new vs old “all devices” ID based on negotiated version.
- Dependencies/integration: architecture-specific x86/APM code uses the global `apm_info` and these command values to talk to firmware.
- Risks/study notes: heavily legacy and architecture-coupled; `APM_DEVICE_BALL` is macro logic over mutable global state, so its value depends on initialization ordering.
