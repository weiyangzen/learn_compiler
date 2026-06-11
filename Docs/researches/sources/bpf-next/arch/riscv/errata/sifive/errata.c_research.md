# Research: sources/bpf-next/arch/riscv/errata/sifive/errata.c

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/errata/sifive/errata.c`
Purpose: SiFive errata detection and alternative patch application for known core issues such as CIP-453 and CIP-1200.

Important symbols/configuration: `struct errata_info_t`; checkers `errata_cip_453_check_func()` and `errata_cip_1200_check_func()`; `errata_list[]`; `sifive_errata_probe()` and `sifive_errata_patch_func()`. CIP-1200 additionally sets `tlb_flush_all_threshold = 0` under MMU.

Dependencies/integration: uses vendor alternative entries with `SIFIVE_VENDOR_ID`; patches with `patch_text_nosync()` under `text_mutex`, skipping early boot.

Risks: errata matching is based on hard-coded `marchid`/`mimpid` windows; patching assumes alt metadata is correct. The warning path is advisory only.

Study notes: unlike Andes, this file actively patches alternatives based on per-CPU errata bitmap.
