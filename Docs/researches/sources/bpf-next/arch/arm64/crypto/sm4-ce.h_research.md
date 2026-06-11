# Research: sources/bpf-next/arch/arm64/crypto/sm4-ce.h

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/crypto/sm4-ce.h`
- Purpose: Small shared header exposing only the SM4 CE helpers needed by other SM4 modules.
- Important symbols: prototypes for `sm4_ce_expand_key`, `sm4_ce_crypt_block`, `sm4_ce_cbc_enc`. Study note: this is intentionally narrow; most assembly entry points remain private to their owning glue files.
