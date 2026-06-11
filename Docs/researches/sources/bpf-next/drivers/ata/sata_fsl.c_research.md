# Research: sources/bpf-next/drivers/ata/sata_fsl.c

Source group: `group-001049-c6fad1bb4b6d`
Grouped report: `Docs/researches/groups/group-001049-c6fad1bb4b6d_research.md`

## `sources/bpf-next/drivers/ata/sata_fsl.c`
- Purpose: Freescale platform SATA controller driver with native command slot/descriptor management, PMP/NCQ support, and sysfs-tunable interrupt coalescing.
- Key symbols/config: large hardware model with host registers (`CQ`, `CA`, `CC`, `CE`, `HCONTROL`, `HSTATUS`, `ICC`) and per-command structures (`cmdhdr_tbl_entry`, `command_desc`, `prde`); `sata_fsl_qc_prep()` builds CFIS/ACMD/PRDT into coherent memory and sets command headers; `sata_fsl_qc_issue()` writes queue bits directly; reset path uses custom `sata_fsl_hardreset()` and `sata_fsl_softreset()` sequences; sysfs attrs `intr_coalescing` and `rx_watermark` expose hardware tuning.
- Dependencies/integration: platform/OF driver using libata PMP port ops; coherent DMA memory per port; host-private register windows (`hcr_base`, `ssr_base`, `csr_base`); suspend/resume restores controller state and CHBA.
- Risks/study notes: several paths manage controller state very manually, including command completion via `CC`; error handling distinguishes fatal controller errors from single-device errors and PMP routing; probe appears to ignore the return value of `ata_host_activate()`, which is worth verifying as an integration bug or historical artifact.
