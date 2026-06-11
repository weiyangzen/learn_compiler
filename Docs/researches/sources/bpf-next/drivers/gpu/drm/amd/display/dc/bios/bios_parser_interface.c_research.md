# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/bios_parser_interface.c

Source group: `group-001379-28ac30415340`
Grouped report: `Docs/researches/groups/group-001379-28ac30415340_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/bios_parser_interface.c`
- Purpose: top-level parser factory/destructor wrapper for the display core.
- Important symbols: `dal_bios_parser_create`, `dal_bios_parser_destroy`.
- Dependencies: both parser constructors (`firmware_parser_create`, `bios_parser_create`), `dc_bios` virtual-function table, and logger/service headers.
- Integration role: chooses parser generation at runtime by trying the new firmware parser first and falling back to the legacy parser for older ASIC BIOS formats; destruction is delegated through `bios->funcs->bios_parser_destroy`.
- Risks: assumes successful constructors always populate `funcs`; destroy path dereferences `bios->funcs` without local null checks.
- Study notes: this file defines the high-level compatibility strategy: one interface, two backends selected by ROM format support.
