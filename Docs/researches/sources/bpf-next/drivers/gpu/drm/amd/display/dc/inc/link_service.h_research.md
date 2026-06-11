# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/link_service.h

Source group: `group-001432-42b8d0a2f757`
Grouped report: `Docs/researches/groups/group-001432-42b8d0a2f757_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/link_service.h`
- Purpose: private top-level link component API; comment block explicitly documents layering and encapsulation rules between DM, DC, and link internals.
- Important symbols: `link_service`, `link_init_data`, `ddc_service_init_data`, factory/destruction routines, and a very large vtable covering detection, resource queries, validation, DPMS, DDC/AUX, DP capabilities, PHY control, IRQ handling, eDP panel control, CTS/test, and tracing.
- Dependencies/integration: includes `core_types.h`; this is the only intended function-pointer entry point from DC into link subcomponents.
- Risks/study notes: interface breadth makes it easy to add leaky coupling; comments strongly discourage adding new APIs casually; many methods are policy-rich and stateful, especially eDP replay/PSR/backlight flows.
