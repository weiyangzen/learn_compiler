# Research: sources/bpf-next/drivers/edac/highbank_l2_edac.c

Source group: `group-001280-b1d6f6d90999`
Grouped report: `Docs/researches/groups/group-001280-b1d6f6d90999_research.md`

## `sources/bpf-next/drivers/edac/highbank_l2_edac.c`
- Purpose: EDAC device driver for Calxeda Highbank L2 cache ECC interrupts.
- Important symbols: `struct hb_l2_drvdata`, IRQ handler `highbank_l2_err_handler()`, OF match table `hb_l2_err_of_match`, probe/remove functions.
- Dependencies: platform resources, OF matching, EDAC device core (`edac_device_alloc_ctl_info()`, `edac_device_handle_ce/ue()`).
- Integration role: maps a small register block, clears single-/double-bit interrupt status, and reports CE/UE events as EDAC device errors rather than MC errors.
- Risks: probe opens a devres group after allocating `dci`, but on `devres_open_group()` failure it returns immediately without freeing `dci`. IRQ handler uses two independent `if` blocks, which is correct but means a shared interrupt that aliases both lines would report both events in one call.
- Study notes: this is one of the smallest EDAC integrations in the set; useful as a reference for the `edac_device_*` path instead of `edac_mc_*`.
