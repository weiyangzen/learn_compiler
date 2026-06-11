# Research: sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_nvram.h

Source group: `group-003283-635b679413ef`
Grouped report: `Docs/researches/groups/group-003283-635b679413ef_research.md`

## `sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_nvram.h`
Purpose: declares the on-media layout for supported Symbios and Tekram NVRAM formats and the external NVRAM API.

Important symbols/configuration:
- `struct Symbios_nvram` defines the 368-byte layout, including host flags, per-target configuration, and SCAM tables.
- `struct Tekram_nvram` defines the 64-byte layout with per-target flags and host options.
- Format constants and bitfields: `SYMBIOS_*`, `TEKRAM_*`, address constants `SYMBIOS_NVRAM_ADDRESS`, `TEKRAM_*_NVRAM_ADDRESS`.
- Union wrapper `struct sym_nvram` with type tags `SYM_SYMBIOS_NVRAM`, `SYM_TEKRAM_NVRAM`, `SYM_PARISC_PDC`.
- Conditional API declarations depending on `SYM_CONF_NVRAM_SUPPORT`.

Dependencies:
- Includes `sym53c8xx.h` for common driver definitions and config macros.
- Optional `struct pdc_initiator` support on PA-RISC.

Integration role:
- Serves as the schema for `sym_nvram.c` parsing/validation and the config source for `sym_nvram_setup_host/target()`.
- The conditional inline stubs allow building the driver without NVRAM support.

Risks:
- Layouts are raw firmware/EEPROM formats, so packing and field sizes matter semantically even without explicit `__packed`.
- The disabled-support stub for `sym_nvram_setup_target` has a different signature than the enabled prototype in the snippet; that mismatch is notable if callers are compiled under both configurations.
- Several bit definitions reuse positions or have ambiguous comments (`SYMBIOS_NO_NVRAM` marked `???`).

Study notes:
- Treat this as a wire-format/schema header, not just constants.
- Cross-reference flags here with the policy translation in `sym_nvram.c` to see which stored settings actually affect runtime.
