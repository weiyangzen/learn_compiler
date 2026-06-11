# Research: sources/bpf-next/include/linux/mfd/dbx500-prcmu.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/dbx500-prcmu.h`
Purpose: generic Ux500 PRCMU API layer that exposes wakeup bits, EPOD/OPP/DDR definitions, firmware-version structure, and thin wrappers onto DB8500-specific implementations. Important symbols: wakeup indices and `PRCMU_WAKEUP()` macro, EPOD IDs/states, clock-source constants, OPP/DDRx enums, `struct prcmu_fw_version`, and wrapper APIs like `prcmu_set_arm_opp()`, `prcmu_request_clock()`, and `prcmu_system_reset()`. Dependencies/integration: includes notifier/error headers, device-tree clock ID bindings, then pulls in `db8500-prcmu.h`; platform selection is compile-time via `CONFIG_UX500_SOC_DB8500`. Risks/study notes: many helpers degrade to no-op stubs on non-DB8500 builds, similar to the backend header; this keeps callers simple but means semantic guarantees depend on Kconfig. The header also defines dummy QoS helpers that always succeed, so real QoS behavior must come from elsewhere.
