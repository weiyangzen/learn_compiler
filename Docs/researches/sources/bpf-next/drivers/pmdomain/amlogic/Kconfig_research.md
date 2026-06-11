# Research: sources/bpf-next/drivers/pmdomain/amlogic/Kconfig

Source group: `group-003094-779efab20b91`
Grouped report: `Docs/researches/groups/group-003094-779efab20b91_research.md`

## `sources/bpf-next/drivers/pmdomain/amlogic/Kconfig`
Purpose: Kconfig menu for Amlogic PM-domain drivers. Important symbols/configuration: `MESON_EE_PM_DOMAINS` for “everything-else” domains and `MESON_SECURE_PM_DOMAINS` for secure-monitor-backed domains, both selecting generic PM-domain OF support. Dependencies: architecture/COMPILE_TEST, `PM && OF`, plus `MESON_SM` and `HAVE_ARM_SMCCC` for the secure variant. Integration role: cleanly splits direct-register and secure-firmware implementations. Risks: secure driver depends on firmware and SMCCC support, so enabling without the surrounding stack is blocked. Study notes: the distinction between EE and secure domains mirrors the two C drivers below.
