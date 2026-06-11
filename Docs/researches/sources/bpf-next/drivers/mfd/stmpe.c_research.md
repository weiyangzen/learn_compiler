# Research: sources/bpf-next/drivers/mfd/stmpe.c

Source group: `group-002295-3c82317d6a9a`
Grouped report: `Docs/researches/groups/group-002295-3c82317d6a9a_research.md`

## `sources/bpf-next/drivers/mfd/stmpe.c`
**Purpose:** the shared STMPE core: variant tables, register maps-by-index, block enable/altfunc logic, IRQ domain/handler, power/reset/autosleep policy, DT child discovery, and child MFD registration. **Key symbols:** exported APIs `stmpe_enable/disable`, register/block accessors, `stmpe_set_altfunc()`, `stmpe_probe()` / `stmpe_remove()`, many `stmpe_variant_info` definitions. **Dependencies/integration:** transport is abstracted through `struct stmpe_client_info`; children are added per variant block list with dynamically patched IRQ resources; regulators `vcc`/`vio` and DT child compatibles drive configuration. **Risks/study notes:** this file is the behavioral center of the STMPE family and contains silicon-specific quirks (no-IRQ variants, reset-bit differences, autosleep layout reuse, special IRQ handling for 801/1600); some resource arrays are static globals whose IRQ start/end fields are mutated at runtime before device creation.
