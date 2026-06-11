# Research: sources/bpf-next/drivers/usb/cdns3/drd.h

Source group: `group-003400-8f4f75bacc63`
Grouped report: `Docs/researches/groups/group-003400-8f4f75bacc63_research.md`

## `sources/bpf-next/drivers/usb/cdns3/drd.h`
- Purpose: register-schema and bitfield header for Cadence DRD/OTG blocks across legacy CDNS3 v0, CDNS3 v1, and CDNSP v2 hardware.
- Important symbols: `struct cdns3_otg_regs`, `struct cdns3_otg_legacy_regs`, `struct cdnsp_otg_regs`, `struct cdns_otg_common_regs`, `struct cdns_otg_irq_regs`, plus all `OTGCMD_*`, `OTGSTS_*`, `OTGIEN_*`, `OVERRIDE_*`, and strap/version macros.
- Dependencies/integration: consumed by `drd.c` and indirectly by role-management code; hardware-version branching depends on these layout differences.
- Risks/study notes: several status bits invert meaning between CDNS3 and CDNSP (`*_READY`, strap values), so this header is the key normalization layer. Small mistakes here would mis-detect role straps or readiness state.
