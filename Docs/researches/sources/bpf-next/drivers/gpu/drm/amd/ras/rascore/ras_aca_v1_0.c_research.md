# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_aca_v1_0.c

Source group: `group-001608-bce0a60e4778`
Grouped report: `Docs/researches/groups/group-001608-bce0a60e4778_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_aca_v1_0.c`
Purpose: ACA IP v1.0 hardware-specific bank matching and ECC parsing rules.

Important symbols/configuration:
- `aca_hwid_mcatypes[]` maps abstract ACA HWIP types to MCA `hwid/mcatype`.
- Matchers distinguish default, GFX, SDMA, MMHUB, and XGMI banks using `IPID` instance IDs and `SYND` error codes.
- Parsers implement domain-specific ECC semantics:
  - `aca_parse_umc_bank()` distinguishes CE/UE/DE using status bits and error-code extension.
  - `aca_parse_bank_default()` treats poison/deferred as DE, otherwise uses queried bank type.
  - `aca_parse_xgmi_bank()` filters counts by extended error code.
- Exports `ras_aca_func_v1_0` with five supported block descriptors.

Dependencies:
- Uses decode macros from `ras_aca_v1_0.h` and status helpers from rascore.

Integration role:
- Supplies `ras_aca.c` with the concrete rules for interpreting raw ACA bank registers on this ACA IP.

Risks:
- The code comments admit several magic values come from SMU headers; mismatches with firmware definitions would break classification.
- Some error-count rules depend on nuanced status/ext-error combinations.

Study notes:
- This file is the actual hardware taxonomy for ACA logs in this subset.
