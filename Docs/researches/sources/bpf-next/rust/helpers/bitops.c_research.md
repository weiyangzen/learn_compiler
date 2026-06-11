# Research: sources/bpf-next/rust/helpers/bitops.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/helpers/bitops.c`
Purpose: Rust helpers for bit operations and fallback find-bit symbols.

Important symbols/configuration: `rust_helper___set_bit`, `rust_helper_set_bit`, etc., plus deliberately unprefixed `_find_first_zero_bit`, `_find_next_zero_bit`, `_find_first_bit`, `_find_next_bit` under `#ifdef`.

Dependencies/integration: Uses `linux/bitops.h` and `linux/find.h`; unprefixed exported names are chosen to match C declarations.

Risks: The conditional fallback behavior means symbol presence depends on whether C already provides definitions. That can affect generated bindings and link behavior per architecture/config.

Study notes: The comment about omitting `rust_helper_` is the key non-obvious detail.
