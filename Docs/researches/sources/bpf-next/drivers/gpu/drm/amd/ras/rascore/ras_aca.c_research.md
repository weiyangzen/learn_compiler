# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_aca.c

Source group: `group-001608-bce0a60e4778`
Grouped report: `Docs/researches/groups/group-001608-bce0a60e4778_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_aca.c`
Purpose: generic ACA (Accelerator Check Architecture) error collection, parsing dispatch, ECC accounting, bad-bank logging, and block-level aggregation.

Important symbols/configuration:
- `aca_banks_update()` is the main flow: query bank count, dump banks, identify matching block, parse ECC info, assign seqnos, log ring entries, and update counters/persistent bad-page records.
- `aca_log_bad_bank()` updates per-socket/die/xcd counters under lock and pushes UMC deferred errors into EEPROM/UMC logging paths.
- `aca_get_bank_seqno()` maps parsed error type to rascore sequence FIFOs.
- `ras_aca_get_block_ecc_count()`, `ras_aca_clear_*()` provide aggregate query/reset behavior.
- `ras_aca_sw_init/hw_init` size and bind block tables based on config/IP function descriptors.

Dependencies:
- Uses MP1 dump/query helpers, log ring, UMC/EEPROM helpers, `ras_aca_v1_0` block descriptors, and many rascore APIs.

Integration role:
- Core analytics layer turning raw firmware MCA/ACA bank dumps into per-block ECC state and logs.

Risks:
- Matching/parsing is table-driven; wrong block identification would misclassify hardware errors.
- Sequence-number behavior around fatal replay (`ue_updated_mark`) is subtle.
- UMC deferred-error persistence differs depending on firmware EEPROM support.

Study notes:
- GFX is handled specially with per-XCD accounting; other blocks aggregate at die level.
