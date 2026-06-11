# Research: sources/bpf-next/arch/arm/mm/proc-v7-3level.S

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/proc-v7-3level.S`
- Purpose: ARMv7 LPAE/long-descriptor MMU primitives.
- Key symbols/config: 64-bit TTBR flag definitions, endian-sensitive register aliases (`rpgdl/rpgdh`, `rl/rh`), `cpu_v7_switch_mm`, `cpu_v7_set_pte_ext`, `v7_ttb_setup`, `v7_crval`, MAIR values in `PRRR`/`NMRR`.
- Dependencies/integration: Used when `CONFIG_ARM_LPAE` selects 3-level tables; relies on 64-bit PTE layout and `swapper_pg_dir`/`TTBR1` split logic.
- Risks/study notes: Endianness handling is explicit and easy to miss. The PTE validity/dirty/read-only translation is much thinner than the short-descriptor case because more semantics live directly in the 64-bit PTE.
