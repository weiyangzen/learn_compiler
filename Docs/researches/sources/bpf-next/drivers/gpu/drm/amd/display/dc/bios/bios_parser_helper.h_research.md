# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/bios_parser_helper.h

Source group: `group-001379-28ac30415340`
Grouped report: `Docs/researches/groups/group-001379-28ac30415340_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/bios_parser_helper.h`
- Purpose: helper declarations plus the `GET_IMAGE` convenience macro used throughout parser code.
- Important symbols: `bios_get_image`, scratch helper declarations, `GET_IMAGE(type, offset)`.
- Dependencies: expects a local variable named `bp` with a `base` member when `GET_IMAGE` is used; that implicit contract is relied on across the parser files.
- Integration role: standardizes BIOS image access and scratch-register helper visibility across both parser generations.
- Risks: `GET_IMAGE` is context-sensitive and can be misused if a function lacks the expected `bp` identifier; it also hides the size argument, which can obscure record-structure assumptions during review.
- Study notes: worth remembering because many parser routines look like direct casts, but are actually guarded reads through this macro.
