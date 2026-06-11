# Research: sources/bpf-next/drivers/mtd/nand/raw/nand_timings.c

Source group: `group-002342-118150e15904`
Grouped report: `Docs/researches/groups/group-002342-118150e15904_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/nand_timings.c`
- Purpose/integration: canonical ONFI SDR/NVDDR timing tables plus helpers that map device timing requirements to a supported ONFI mode and materialize `nand_interface_config` objects.
- Important symbols/deps: static `onfi_sdr_timings[]` and `onfi_nvddr_timings[]`, `nand_get_reset_interface_config()`, `onfi_find_closest_{sdr,nvddr}_mode()`, `onfi_fill_interface_config()`. Dynamic fields like `tPROG`, `tBERS`, `tR`, `tCCS`, and fast `tCAD` are patched from `chip->parameters.onfi`.
- Risks/study notes: mode selection is a “highest mode that still satisfies minimums” search over the baked tables; out-of-range timing modes only warn. For non-ONFI chips, large default maxima (`ONFI_DYN_TIMING_MAX`) intentionally avoid over-constraining program/erase timing.
