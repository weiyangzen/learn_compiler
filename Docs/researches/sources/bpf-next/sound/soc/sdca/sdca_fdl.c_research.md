# Research: sources/bpf-next/sound/soc/sdca/sdca_fdl.c

Source group: `group-004383-4db0184d1be9`
Grouped report: `Docs/researches/groups/group-004383-4db0184d1be9_research.md`

## `sources/bpf-next/sound/soc/sdca/sdca_fdl.c`
- Purpose: Implements SDCA File Download (FDL): reset handling, firmware file selection, UMP transfer, interrupt-driven FDL state machine, and timeout/recovery paths.
- Key symbols: `sdca_reset_function()` writes `FUNCTION_ACTION`; `sdca_fdl_sync()` waits for function FDL completion via completions on FDL interrupts; `sdca_fdl_process()` owns the host/device handshake around `FDL_STATUS`; `fdl_load_file()` chooses ACPI SWF vs disk firmware and sends it with `sdca_ump_write_message()`.
- Dependencies/integration: tied to `sdca_interrupts.c` for FDL owner IRQs, `sdca_ump.c` for message transport, and `sdca_function_data.fdl_data` parsed from DisCo/SWFT.
- Risks/study notes: firmware resolution order is “ACPI SWFT, then SKU-specific disk file, then generic disk file”; timeout/error handling resets the function and disables/cancels remaining FDL work; several flows assume valid FDL metadata and matching interrupts are present.
