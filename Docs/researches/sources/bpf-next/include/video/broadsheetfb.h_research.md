# Research: sources/bpf-next/include/video/broadsheetfb.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/video/broadsheetfb.h`
Purpose: command/register definitions and board-ops interface for the Broadsheet e-paper framebuffer driver. Important symbols are `broadsheetfb_par` and `broadsheet_board`; integration is explicit board callback wiring, so behavioral risk sits in platform-specific implementations rather than this header.
