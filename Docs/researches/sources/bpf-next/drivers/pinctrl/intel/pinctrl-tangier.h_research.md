# Research: sources/bpf-next/drivers/pinctrl/intel/pinctrl-tangier.h

Source group: `group-003001-ebe4b3ac3547`
Grouped report: `Docs/researches/groups/group-003001-ebe4b3ac3547_research.md`

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-tangier.h`
- Purpose: shared Tangier private ABI for SoC data and the core implementation.
- Important symbols: `TNG_FAMILY_LEN`, `struct tng_family`, `TNG_FAMILY`/`TNG_FAMILY_PROTECTED`, `struct tng_pinctrl`, and `devm_tng_pinctrl_probe()`.
- Dependencies/integration: includes `pinctrl-intel.h` types and generic pinctrl types; consumed by Tangier SoC-specific drivers and `pinctrl-tangier.c`.
- Risks/study notes: `struct tng_pinctrl` mixes static SoC description pointers with runtime state (`pctldesc`, `pctldev`, lock), so callers must provide immutable tables but expect probe to duplicate mutable family storage.
