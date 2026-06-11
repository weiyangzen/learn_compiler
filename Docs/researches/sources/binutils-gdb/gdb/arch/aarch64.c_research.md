# Research: sources/binutils-gdb/gdb/arch/aarch64.c

Source group: `group-000280-956bd340a992`
Grouped report: `Docs/researches/groups/group-000280-956bd340a992_research.md`

## `sources/binutils-gdb/gdb/arch/aarch64.c`
- Purpose: generic AArch64 target-description composition and pointer-top-bit/PAC-mask helpers.
- Important symbols: `aarch64_create_target_description`, `aarch64_remove_top_bits`, `aarch64_mask_from_pac_registers`.
- Dependencies/integration: composes many generated features (`core`, `fpu`/`sve`, `pauth`, `mte`, `sme`, `tls`, `gcs`, `fpmr`); uses `sve_vl_from_vq`.
- Risks: feature interaction is order-sensitive for register numbering; PAC-mask selection deliberately chooses the “larger coverage” mask when masks differ, which is a policy choice rather than proof of correctness.
- Study notes: descriptor generation is feature-flag driven via `aarch64_features`; top-bit stripping is separate and reusable.
