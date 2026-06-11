# Research: sources/bpf-next/arch/powerpc/boot/planetcore.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/planetcore.c`
Purpose: PlanetCore firmware table parsing and DT fixup helpers. Key symbols: `planetcore_prepare_table()`, `planetcore_get_key/get_decimal/get_hex()`, `planetcore_set_mac_addrs()`, `planetcore_set_stdout_path()`, `mac_table`. Dependencies: local `strtoull`, DT helpers, property-path lookup. Role: converts newline-delimited `key=value` firmware data into memory/clock/MAC/console configuration for EP boards. Risks/study: parsing is intentionally simple and does not handle whitespace/sign/prefixes; MAC derivation depends on specific bit patterns in the `EA` tag.
