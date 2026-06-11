# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/bios_parser_helper.c

Source group: `group-001379-28ac30415340`
Grouped report: `Docs/researches/groups/group-001379-28ac30415340_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/bios_parser_helper.c`
- Purpose: low-level BIOS-image access and scratch-register helpers shared by parser code.
- Important symbols: `bios_get_image`, `bios_is_accelerated_mode`, `bios_set_scratch_acc_mode_change`, `bios_set_scratch_critical_state`.
- Dependencies: `dc_bios` layout, register helper macros from `reg_helper.h`, and `bios->regs` mappings supplied elsewhere in the display stack.
- Integration role: `bios_get_image` is the core bounds-checked byte accessor behind `GET_IMAGE`; scratch helpers are the parser’s interface to BIOS-driver handshake bits in `BIOS_SCRATCH_6`.
- Risks: `bios_get_image` uses `offset + size < bp->bios_size`, so a request exactly ending at `bios_size` is rejected; safe but slightly strict. Register helpers assume `bios->regs` and context are initialized correctly.
- Study notes: this is the lowest-level shared utility file. Almost every parser read path goes through `bios_get_image`, so its bounds semantics matter when reasoning about table access failures.
