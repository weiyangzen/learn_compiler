# Research: sources/bpf-next/drivers/pinctrl/freescale/pinctrl-mxs.h

Source group: `group-002999-144a89c5fab2`
Grouped report: `Docs/researches/groups/group-002999-144a89c5fab2_research.md`

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-mxs.h`
- Purpose: Shared ABI/header for the MXS pinctrl core and SoC-specific descriptors.
- Important symbols/config: register helper constants `SET/CLR/TOG`; mux ID encoding macros `MUXID_TO_PINID`, `MUXID_TO_MUXSEL`; pin config bit layout with presence bits `PULL_PRESENT`, `VOL_PRESENT`, `MA_PRESENT`; SoC description structs `mxs_function`, `mxs_group`, `mxs_regs`, `mxs_pinctrl_soc_data`.
- Dependencies/integration: `pinctrl-mxs.c` consumes these structures directly; SoC-specific drivers are expected to populate `regs`, `pins`, and pin/group/function arrays using this schema.
- Risks/study notes: `struct mxs_group.config` is only `u8`, matching the compact config encoding here; any future expansion of bitfields beyond 8 bits would break the cached representation first.
