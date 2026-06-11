# Research: sources/bpf-next/drivers/platform/x86/dell/dell-smbios.h

Source group: `group-003082-64e21d017497`
Grouped report: `Docs/researches/groups/group-003082-64e21d017497_research.md`

## `sources/bpf-next/drivers/platform/x86/dell/dell-smbios.h`
- Purpose: public header for the Dell SMBIOS subsystem.
- Important symbols:
  - Kernel-only class/select constants and token IDs used by other Dell drivers.
  - Firmware ABI structs `calling_interface_token` and `calling_interface_structure`.
  - Core APIs for backend registration, request construction, token lookup, notifier handling, and backend init/exit.
  - Conditional stubs for WMI/SMM backends when configs are disabled.
- Dependencies/config: standard device types and `uapi/linux/wmi.h`.
- Integration role: shared contract across `dell-laptop`, `dell-pc`, SMBIOS base, and both transport backends.
- Risks:
  - Token constants are part of the policy boundary; the blacklist in `dell-smbios-base.c` depends on these identifiers staying aligned.
- Study notes: this header is the cleanest summary of the SMBIOS API surface exposed to peer drivers.
