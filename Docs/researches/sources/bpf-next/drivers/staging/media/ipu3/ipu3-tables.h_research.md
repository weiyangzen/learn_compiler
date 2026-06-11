# Research: sources/bpf-next/drivers/staging/media/ipu3/ipu3-tables.h

Source group: `group-003337-3e1148639615`
Grouped report: `Docs/researches/groups/group-003337-3e1148639615_research.md`

## `sources/bpf-next/drivers/staging/media/ipu3/ipu3-tables.h`
- Purpose: declares fixed tuning/config tables and defaults consumed by the IPU3 CSS pipeline.
- Important symbols: scaler/BDS constants (`IMGU_BDS_*`, `IMGU_SCALER_*`), LUT sizes, `struct imgu_css_bds_config`, `struct imgu_css_xnr3_vmem_defaults`, and many `extern const` default parameter blocks for BNR/DM/CCM/Gamma/CSC/CDS/SHD/AE/AWB/AF.
- Dependencies: `linux/bitops.h`, ABI types from `ipu3-abi.h`, and UAPI config structs.
- Integration role: this is a pure declaration header; real table contents live elsewhere and are expected to match firmware/UAPI layout exactly.
- Risks: ABI/layout drift would silently corrupt firmware programming; these declarations are strongly coupled to fixed-size hardware tables.
- Study notes: treat it as the catalog of “factory defaults” and lookup tables referenced by CSS configuration code.
