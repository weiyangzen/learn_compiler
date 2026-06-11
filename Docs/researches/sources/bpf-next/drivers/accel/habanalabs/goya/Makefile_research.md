# Research: sources/bpf-next/drivers/accel/habanalabs/goya/Makefile

Source group: `group-000985-4ca43a6cd876`
Grouped report: `Docs/researches/groups/group-000985-4ca43a6cd876_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/goya/Makefile`
Purpose: Kbuild fragment listing the object files that make up the Goya-specific HabanaLabs driver portion.

Important symbols/configuration:
- `HL_GOYA_FILES := goya/goya.o goya/goya_security.o goya/goya_hwmgr.o goya/goya_coresight.o`
- This is configuration-by-composition only; no conditional logic is visible here.

Dependencies and integration:
- Consumed by a higher-level Makefile in the driver tree to assemble the final module/object set for the Goya ASIC path.
- The listed objects imply four main Goya implementation areas: core device logic, security, hardware management, and CoreSight support.

Risks:
- Entirely manual file inventory: adding/removing a Goya source file requires updating this list or the build will omit functionality or fail at link time.
- No visible feature gating here, so conditional inclusion must happen in parent build files or in source-level `#ifdef`s.

Study notes:
- Useful as an architecture breadcrumb: Goya support is split into a small number of coarse subsystems, with security isolated into its own compilation unit just like Gaudi2.
