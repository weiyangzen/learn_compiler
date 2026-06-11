# Research: sources/bpf-next/drivers/edac/qcom_edac.c

Source group: `group-001282-56f1614507de`
Grouped report: `Docs/researches/groups/group-001282-56f1614507de_research.md`

## `sources/bpf-next/drivers/edac/qcom_edac.c`
- Purpose: Qualcomm LLCC EDAC driver for Tag RAM and Data RAM ECC errors in the LLC controller.
- Important symbols/config:
  - Error classes are enumerated as `LLCC_DRAM_CE/UE` and `LLCC_TRAM_CE/UE`.
  - `edac_reg_data[]` describes syndrome-register counts and count/way masks per error class.
  - `qcom_llcc_core_setup()` programs LLCC interrupt propagation and single-bit error threshold.
  - `dump_syn_reg_values()` reads syndrome/count/way registers from a bank and then clears interrupt/counter status.
  - `llcc_ecc_irq_handler()` scans all banks for DRP/TRP CE/UE bits and emits EDAC device events.
  - Probe prefers IRQ mode if `ecc_irq` is provided by the LLCC driver; otherwise it falls back to polling every 5 seconds.
- Dependencies: platform data supplied by the LLCC driver (`struct llcc_drv_data` with regmaps and offsets), `regmap`, EDAC device core, and LLCC-specific headers.
- Integration role: secondary platform driver layered on top of the LLCC core driver; `pdev->dev.platform_data` is the interface boundary.
- Risks:
  - Tight coupling to LLCC-provided platform data; no local validation of structure ownership/versioning.
  - Bank scan logic treats CE and UE with `if/else if`, so only one DRP and one TRP class per bank are handled per pass.
  - `edac_device_del_device(edev_ctl->dev)` in remove relies on the stored `dev` pointer; correct, but easy to misread.
- Study notes: most hardware knowledge is abstracted behind `llcc_edac_reg_offset`; the driver is primarily orchestration and reporting.
