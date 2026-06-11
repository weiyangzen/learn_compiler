# Research: sources/bpf-next/arch/arm64/kernel/pi/kaslr_early.c

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/pi/kaslr_early.c`
Purpose: extremely early KASLR seed extraction and offset calculation for PI boot. Important symbols are `get_kaslr_seed()` and `kaslr_early_init()`. Dependencies include writable FDT access to `kaslr-seed`, optional RNDR support, command-line disable checks, and address-space constants like `VMALLOC_END` / `KIMAGE_VADDR`. Integration role: provides the entropy-derived high bits of the eventual virtual image displacement before normal kernel C runtime exists. Risks are deliberate fallbacks: no seed or no RNDR disables KASLR, and the range calculation assumes the “middle half” of vmalloc space is safe. Study notes: this only computes the seeded part; low alignment bits come from physical placement later.
