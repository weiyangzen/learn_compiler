# Research: sources/bpf-next/arch/arm/mach-bcm/platsmp-brcmstb.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-bcm/platsmp-brcmstb.c`
- Purpose and role: Broadcom STB SMP and CPU hotplug implementation using syscon-like CPU power/reset/HIF controller blocks.
- Key symbols/config: power-zone bit definitions, `brcmstb_cpu_ctrl_setup()`, `brcmstb_boot_secondary()`, hotplug helpers `brcmstb_cpu_die/kill()`, and `CPU_METHOD_OF_DECLARE(... "brcm,brahma-b15" ...)`.
- Dependencies, risks, study notes: this code assumes DT properties `syscon-cpu` and `syscon-cont` with indexed offsets, plus non-coherent per-CPU software state for hotplug. Power sequencing is complex and panics on timeout, so hardware/DT mismatches are severe.
