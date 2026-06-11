# Research: sources/bpf-next/drivers/ufs/core/ufshcd-crypto.c

Source group: `group-003394-28fb31d78547`
Grouped report: `Docs/researches/groups/group-003394-28fb31d78547_research.md`

## `sources/bpf-next/drivers/ufs/core/ufshcd-crypto.c`
- Purpose: integrates UFS hardware inline encryption with the block-layer crypto profile/keyslot model.
- Important symbols: `ufs_crypto_algs[]` maps block crypto modes to UFS algorithm/key-size pairs; `ufshcd_program_key()` writes config entries to hardware registers; `ufshcd_crypto_keyslot_program()/evict()` implement `blk_crypto_ll_ops`; `ufshcd_hba_init_crypto_capabilities()` discovers and advertises hardware crypto support; `ufshcd_crypto_enable()` decides whether `CRYPTO_GENERAL_ENABLE` should be used after reset.
- Dependencies: `blk-crypto`, UFS crypto capability/config register layout, runtime HBA hold/release around MMIO writes, vendor quirk bits, and optional vendor-managed custom crypto profiles.
- Integration role: translates Linux block encryption requests into UFS keyslot programming and advertises supported modes/data-unit sizes upstream.
- Risks: programming order matters (`CFGE` cleared first, dword 16 written last); only AES-256-XTS is mapped in visible code; reset may wipe keyslots so reprogramming is required; init failure clears `UFSHCD_CAP_CRYPTO`, silently downgrading feature availability.
