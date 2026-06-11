# Research: sources/bpf-next/arch/arm/mach-bcm/platsmp.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-bcm/platsmp.c`
- Purpose and role: shared Broadcom SMP bringup for multiple families: Kona mobile, BCM23550, NSP, BCM2836-class.
- Key symbols/config: `scu_a9_enable()`, `kona_boot_secondary()`, `bcm23550_boot_secondary()`, `nsp_boot_secondary()`, `bcm2836_boot_secondary()`, plus multiple `CPU_METHOD_OF_DECLARE()` registrations.
- Dependencies, risks, study notes: several distinct wakeup mechanisms coexist here: encoded boot register + `sev`, CDC command block, ROM LUT write + IPI, and mailbox register write. Study the DT property `secondary-boot-reg` because it is the key per-CPU contract for the Kona/NSP paths.
