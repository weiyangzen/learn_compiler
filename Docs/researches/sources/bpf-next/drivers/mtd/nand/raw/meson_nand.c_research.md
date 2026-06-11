# Research: sources/bpf-next/drivers/mtd/nand/raw/meson_nand.c

Source group: `group-002340-cb101b02f60e`
Grouped report: `Docs/researches/groups/group-002340-cb101b02f60e_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/meson_nand.c`
- Purpose: Amlogic Meson NAND controller driver using DMA-centric transfers, BCH hardware ECC, optional scrambling, and controller-specific handling for boot pages.
- Important symbols/configuration: command/register macros (`NFC_REG_CMD`, `CMDRWGEN`, `NFC_CMD_*`), ECC mode tables (`meson_ecc[]`, `meson_gxl_ecc_caps`, `meson_axg_ecc_caps`), and per-chip/controller structs (`meson_nfc_nand_chip`, `meson_nfc`). Each ECC step reserves 2 “user” bytes plus parity bytes in OOB.
- Dependencies: raw NAND core, NAND ECC capability helpers (`nand_ecc_choose_conf()`), DMA mapping APIs, Linux clock framework including a custom divider clock, IRQ completion, and DT child nodes with `reg`/`nand-rb` plus optional boot-media properties.
- Integration role: attach-time code chooses a supported ECC configuration, allocates per-chip staging buffers, installs page/raw/OOB hooks, and exposes a generic `exec_op` path that emits controller FIFO commands and uses bounce buffers when the NAND core passes DMA-unsafe stack or unaligned buffers.
- Risks: 16-bit bus is rejected; raw transfers are capped by `NFC_CMD_RAW_LEN`; the driver has separate R/B-pin and “no R/B pin” wait flows, the latter emulating readiness via status polling plus interrupt. ECC handling is sensitive to scrambling, because uncorrectable-but-erased pages are recognized through `ECC_ZERO_CNT()` heuristics.
- Study notes: the hot path is `meson_nfc_rw_cmd_prepare_and_execute()` + DMA setup + `meson_nfc_cmd_access()`. For reads, `meson_nfc_check_ecc_pages_valid()` waits until metadata words show `ECC_COMPLETE`, then `meson_nfc_ecc_correct()` interprets per-step info words. Boot-page handling is a special short-mode path in `meson_nfc_cmd_access()`.
