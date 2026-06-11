# Research: sources/bpf-next/include/linux/firmware/samsung/exynos-acpm-protocol.h

Source group: `group-003757-5b5527aec2bd`
Grouped report: `Docs/researches/groups/group-003757-5b5527aec2bd_research.md`

## `sources/bpf-next/include/linux/firmware/samsung/exynos-acpm-protocol.h`
- Purpose: front-door protocol header for Samsung Exynos ACPM firmware services, focused on DVFS and PMIC register access.
- Important symbols: operation tables `struct acpm_dvfs_ops`, `struct acpm_pmic_ops`, combined under `struct acpm_ops`; `struct acpm_handle` is just an ops carrier.
- Dependencies/config: uses forward declarations for `acpm_handle`, `device_node`, `device`; `devm_acpm_get_by_node()` exists only when `CONFIG_EXYNOS_ACPM_PROTOCOL` is enabled, otherwise returns `NULL`.
- Integration role: consumer drivers obtain a handle by DT node and dispatch through firmware-provided ops instead of hardcoding mailbox/register protocol.
- Risks: null-handle fallback on disabled config is easy to misuse if callers do not check for absence; PMIC APIs expose raw byte-level register semantics, so type/reg/chan arguments must match firmware expectations exactly.
- Study notes: this is an interface header, not an implementation; main thing to trace later is who fills `acpm_handle.ops`.
