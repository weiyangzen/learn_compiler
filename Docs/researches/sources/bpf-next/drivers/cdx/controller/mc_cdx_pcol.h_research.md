# Research: sources/bpf-next/drivers/cdx/controller/mc_cdx_pcol.h

Source group: `group-001081-23f76bf31dbd`
Grouped report: `Docs/researches/groups/group-001081-23f76bf31dbd_research.md`

## `sources/bpf-next/drivers/cdx/controller/mc_cdx_pcol.h`
- Purpose: protocol constant header for CDX-related MCDI commands and generic MCDI framing/error codes.
- Important symbols: MCDI header bitfield definitions, error code constants (`MC_CMD_ERR_*`), payload size limit `MCDI_CTL_SDU_LEN_MAX_V2`, and the full command set for CDX bus enumeration, device config, bus up/down, reset, control flags, and MSI programming.
- Dependencies: consumed by MCDI helpers/macros and command wrapper code.
- Integration role: this is the ABI contract between Linux and firmware; offsets/lengths drive `MCDI_*` accessor macros in wrapper functions.
- Risks: protocol comments mention dynamic enumeration generation counts and `EAGAIN` semantics, but caller code shown here does not implement retry/restart loops around all such cases; any offset mismatch is ABI-breaking.
- Study notes: when studying firmware exchanges, start with this file, then see `mcdi_functions.c` for how each command is marshalled.
