# Research: sources/bpf-next/arch/x86/boot/apm.c

Source group: `group-000900-30d3b435827e`
Grouped report: `Docs/researches/groups/group-000900-30d3b435827e_research.md`

## `sources/bpf-next/arch/x86/boot/apm.c`
- Purpose: probes for and records APM BIOS information into `boot_params`.
- Important symbols/configuration: `query_apm_bios()`, `boot_params.apm_bios_info.*`; BIOS calls use INT `0x15`, AH `0x53`.
- Dependencies/integration: relies on `struct biosregs`, `initregs()`, and `intcall()` from `boot.h`; compiled into setup only when `CONFIG_X86_APM_BOOT`.
- Integration role: collects APM segments/offsets and flags for later kernel consumption on 32-bit APM-capable boots.
- Risks: depends on buggy legacy BIOS interfaces; code writes some output fields before checking carry on the connect call, so callers must trust the final return value, not partial contents.
- Study notes: performs installation check, disconnect, 32-bit connect, then re-checks installation because some BIOSes expose different flags after connect.
