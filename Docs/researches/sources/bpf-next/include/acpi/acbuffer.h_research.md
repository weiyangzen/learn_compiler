# Research: sources/bpf-next/include/acpi/acbuffer.h

Source group: `group-003710-1837573422a2`
Grouped report: `Docs/researches/groups/group-003710-1837573422a2_research.md`

## `sources/bpf-next/include/acpi/acbuffer.h`
- Purpose: defines typed views for ACPI predefined-name buffers (`_FDE`, `_GRT`/`_SRT`, `_GTM`, `_PLD`) so ACPICA and kernel code can decode firmware-returned binary payloads without C bitfields.
- Important symbols: `struct acpi_fde_info`, `acpi_grt_info`, `acpi_gtm_info`, and especially `struct acpi_pld_info`, which is the decoded `_PLD` form returned by `acpi_decode_pld_buffer`; `_PLD` access is driven by `ACPI_PLD_GET_*`/`SET_*` macros and buffer-size constants for revision 1 vs 2.
- Dependencies/integration: relies on ACPICA integer typedefs plus `ACPI_GET_BITS`/`ACPI_SET_BITS` and mask macros defined elsewhere; this header is pulled into public ACPICA interfaces via `acpixf.h`.
- Risks/study notes: correctness depends on exact ACPI bit offsets and revision-specific lengths; setters are intended for BIOS-side construction, while OS-side consumers should prefer decoded `acpi_pld_info`; review `_PLD` macros alongside spec bit numbering because naming like `GET_VERTICAL`/`GET_HORIZONTAL` maps to packed positions, not enum types.
