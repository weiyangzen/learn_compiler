# Research: sources/bpf-next/drivers/scsi/aic94xx/Kconfig

Source group: `group-003175-02b13478de3e`
Grouped report: `Docs/researches/groups/group-003175-02b13478de3e_research.md`

## `sources/bpf-next/drivers/scsi/aic94xx/Kconfig`
- Purpose: Kconfig entry for the separate aic94xx SAS/SATA driver, not the legacy aic7xxx parallel SCSI stack.
- Important symbols/config: `SCSI_AIC94XX` tristate depends on `PCI && HAS_IOPORT`, selects `SCSI_SAS_LIBSAS` and `FW_LOADER`; `AIC94XX_DEBUG` bool defaults `y`.
- Dependencies/integration: build-time only; controls whether `drivers/scsi/aic94xx/Makefile` objects are compiled and whether debug macros are enabled.
- Risks/study notes: default-on debug option can materially change logging/noise in enabled builds; this file shows the subtree includes a second, newer Adaptec driver family.
