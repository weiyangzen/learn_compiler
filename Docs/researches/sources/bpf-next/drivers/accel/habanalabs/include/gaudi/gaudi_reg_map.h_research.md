# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/gaudi_reg_map.h

Source group: `group-001000-052dec8fc41a`
Grouped report: `Docs/researches/groups/group-001000-052dec8fc41a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/gaudi_reg_map.h`
- Purpose: aliases selected PSOC scratchpad/cold-reset registers to semantic names.
- Important symbols/config: macros like `mmHW_STATE`, `mmGIC_*_POLL_REG`, boot status/error/version offsets, update status/command, `mmPREBOOT_PCIE_EN`, `mmCOLD_RST_DATA`, `mmUPD_PENDING_STS`, all mapped onto `mmPSOC_GLOBAL_CONF_*` registers.
- Dependencies: requires prior visibility of `mmPSOC_GLOBAL_CONF_*` register macros from another register header.
- Integration role: narrows a generic scratchpad register bank into a firmware/bootloader communication map used by host-side control paths.
- Risks: pure alias layer, so the semantic meaning exists only in names/comments; if underlying scratchpad allocation changes, all boot/update flows depending on these aliases break.
- Study notes: this is effectively a firmware mailbox map rather than a generic register map.
