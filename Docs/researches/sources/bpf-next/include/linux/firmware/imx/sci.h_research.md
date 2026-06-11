# Research: sources/bpf-next/include/linux/firmware/imx/sci.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/firmware/imx/sci.h`
- Purpose: umbrella public SCI header that exposes SCU IPC plus PM/RM/MISC service APIs and IRQ-related helpers.
- Important symbols: SCU notifier/IRQ control functions and `imx_scu_soc_init()`, all config-gated on `CONFIG_IMX_SCU`.
- Dependencies/integration: includes `ipc.h` and service-specific headers `svc/misc.h`, `svc/pm.h`, `svc/rm.h`; this is the common include for i.MX SCU clients.
- Risks/study notes: disabled-config stubs consistently return `-EOPNOTSUPP`, making this header safe for broad inclusion.
