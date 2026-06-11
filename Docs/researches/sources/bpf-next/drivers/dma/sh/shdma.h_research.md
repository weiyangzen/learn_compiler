# Research: sources/bpf-next/drivers/dma/sh/shdma.h

Source group: `group-001270-04e5defda458`
Grouped report: `Docs/researches/groups/group-001270-04e5defda458_research.md`

## `sources/bpf-next/drivers/dma/sh/shdma.h`
- **Purpose:** private glue header binding the generic SHDMA base types to the Renesas SuperH concrete driver.
- **Key types:** `sh_dmae_chan` extends `shdma_chan` with hardware base pointers, transfer-size shift, PM error field, selected slave address, and matched slave config. `sh_dmae_device` extends `shdma_dev` with controller-specific pdata, channel register windows, DMARS base, and CHCR interrupt-bit metadata.
- **Descriptor layout:** `sh_dmae_desc` embeds a hardware register image (`sar/dar/tcr`) plus the generic `shdma_desc`, matching the `desc_size`/`embedded_desc` expectations in `shdma-base.c`.
- **Integration role:** provides the concrete driver’s type conversions and shared structure definitions used by `shdmac.c`.
- **Visible risks:** the macros `to_sh_desc` and `tx_to_sh_desc` reference `struct sh_desc`, which is not defined in this header excerpt; that looks like stale or suspicious naming in the visible code.
- **Study notes:** this header is small but important because it explains how the generic base library stores controller-specific register programming alongside common descriptor metadata.
