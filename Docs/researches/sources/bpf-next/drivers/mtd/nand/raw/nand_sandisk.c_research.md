# Research: sources/bpf-next/drivers/mtd/nand/raw/nand_sandisk.c

Source group: `group-002342-118150e15904`
Grouped report: `Docs/researches/groups/group-002342-118150e15904_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/nand_sandisk.c`
- Purpose/integration: minimal SanDisk manufacturer hook that overrides interface timing selection for model strings starting with `SDTNQGAMA`.
- Important symbols/deps: `sdtnqgama_choose_interface_config()` fills ONFI SDR mode 0 via `onfi_fill_interface_config()` and then asks `nand_choose_best_sdr_timings()` to refine it; `sandisk_nand_init()` installs that callback in `chip->ops`.
- Risks/study notes: this file is deliberately narrow. Behavior is entirely model-string gated, so it only affects devices whose ONFI model text matches the prefix.
