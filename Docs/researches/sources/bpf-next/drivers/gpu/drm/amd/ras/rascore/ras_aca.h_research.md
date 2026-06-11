# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_aca.h

Source group: `group-001608-bce0a60e4778`
Grouped report: `Docs/researches/groups/group-001608-bce0a60e4778_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_aca.h`
Purpose: ACA type definitions and public APIs.

Important symbols/configuration:
- Defines maximum topology sizes, error masks, ACA register indices, raw/parsed bank structures, ECC count hierarchies (`socket -> aid -> xcd`), block descriptors, and `struct ras_aca`.
- `struct aca_bank_hw_ops` provides the parser/matcher plugin interface.
- Declares init/fini/update/query/reset helpers and fatal-mark helpers.

Dependencies:
- Includes `ras.h`.

Integration role:
- Shared contract for ACA generic logic and ACA IP-version-specific match/parse implementations.

Risks:
- Max constants here must stay aligned with higher-level topology config.
- `aca_blk[MAX_ACA_RAS_BLOCK]` reserves more slots than currently defined blocks; consumers must respect `blk_info` presence.

Study notes:
- The separation between `aca_block_info` and `aca_block` mirrors hardware descriptor vs runtime state.
