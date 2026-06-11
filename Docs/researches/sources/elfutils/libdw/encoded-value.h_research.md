# Research: sources/elfutils/libdw/encoded-value.h

Source group: `group-004711-3097eadec8ef`
Grouped report: `Docs/researches/groups/group-004711-3097eadec8ef_research.md`

## `sources/elfutils/libdw/encoded-value.h`
Purpose: shared helpers for decoding DW_EH_PE encoded pointers/lengths in CFI/unwinder paths. Important symbols: `encoded_value_size`, `__libdw_cfi_read_address_inc`, `read_encoded_value`; supports pc-relative/data-relative/aligned/indirect forms and both raw `.eh_frame` and relocation-aware `.debug_frame`. Dependencies/integration: included by `fde.c`; relies on `Dwarf_CFI`, `memory-access.h`, section-size bounds, and libdw error setting. Risks/study notes: this is low-level binary parsing with subtle endian/width/relative-base rules; the `DW_EH_PE_uleb128` size loop appears to return on continuation bytes instead of termination bytes, which is worth close verification.
