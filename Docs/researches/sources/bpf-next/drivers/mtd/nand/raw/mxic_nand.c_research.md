# Research: sources/bpf-next/drivers/mtd/nand/raw/mxic_nand.c

Source group: `group-002340-cb101b02f60e`
Grouped report: `Docs/researches/groups/group-002340-cb101b02f60e_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/mxic_nand.c`
- Purpose: Macronix “multi-interface” raw NAND controller driver that implements NAND core `exec_op` directly over a generic command/address/data engine, plus interface-frequency tuning.
- Important symbols/configuration: host-controller registers (`HC_CFG`, `INT_STS`, `SS_CTRL`, `ONFI_DIN_CNT`, `DATA_STROB`, `IDLY_CODE`), controller struct `mxic_nand_ctlr`, and helpers for manual chip-select, per-transfer byte pumping (`mxic_nfc_data_xfer()`), and clock/phase/input-delay setup.
- Dependencies: raw NAND core `exec_op`/`setup_interface`, three clocks (`ps`, `send`, `send_dly`), IRQ completion for ready/busy, and DT child NAND node discovery. The file includes `internals.h` and software-Hamming headers, but does not install custom ECC hooks here.
- Integration role: the controller is exposed as a single-chip NAND controller (`nand_scan(..., 1)`), with each NAND operation decomposed instruction-by-instruction into controller register programming and FIFO transfers. Timing negotiation converts `tRC_min` into a controller frequency and, for fast SDR timings, enables EDO strobe mode.
- Risks: implementation is intentionally minimal: no multi-chip logic, no controller-specific ECC path, and data transfers are small polling loops on TX/RX FIFO status. Readiness handling depends on the `INT_RDY_PIN` interrupt path and manual CS sequencing.
- Study notes: `mxic_nfc_exec_op()` is the whole command engine. For performance/timing behavior, read `mxic_nfc_set_freq()` and `mxic_nfc_setup_interface()`: the driver reprograms clock rate, delayed clock phase, and input delay taps rather than using richer NAND-mode abstractions.
