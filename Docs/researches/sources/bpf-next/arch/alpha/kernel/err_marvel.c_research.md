# Research: sources/bpf-next/arch/alpha/kernel/err_marvel.c

Source group: `group-000678-a82547cd5dbd`
Grouped report: `Docs/researches/groups/group-000678-a82547cd5dbd_research.md`

## `sources/bpf-next/arch/alpha/kernel/err_marvel.c`
Purpose: Marvel/EV7 platform machine-check and system-event decoder, especially IO7 error collection, classification, printing, and acknowledgement.
Important symbols: `marvel_machine_check`, `marvel_process_logout_frame`, `marvel_process_io_error`, `marvel_find_io7_with_error`; many local `IO7__*` bitfield macros decode PAL logout subpackets and IO7 CSR state; `CONFIG_VERBOSE_MCHECK` gates almost all human-readable decoding.
Dependencies/integration: consumes EV7 logout data via `ev7_collect_logout_frame_subpackets`, walks live IO7 hardware via `marvel_next_io7`, acknowledges errors by writing IO7/POx CSRs, and falls back to `ev7_machine_check` for unknown vectors.
Risks/study notes: logic mixes PAL-provided subpackets with live hardware re-scan because the reported CPU may not own the failing IO7; the code intentionally dismisses a specific PCI-X bridge probing signature; many helpers are print-only, so non-verbose builds retain disposition logic but lose detailed diagnostics.
