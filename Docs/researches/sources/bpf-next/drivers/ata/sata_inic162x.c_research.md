# Research: sources/bpf-next/drivers/ata/sata_inic162x.c

Source group: `group-001049-c6fad1bb4b6d`
Grouped report: `Docs/researches/groups/group-001049-c6fad1bb4b6d_research.md`

## `sources/bpf-next/drivers/ata/sata_inic162x.c`
- Purpose: Initio 162x SATA driver using controller-specific IDMA, but the file itself warns that support is broken and prone to data corruption.
- Key symbols/config: hardware is modeled with `inic_cpb`, `inic_prd`, and `inic_pkt`; `inic_qc_prep()` fills one packet per command and points a CPB lookup table at it; `inic_qc_issue()` starts IDMA directly; custom SCR access uses `PORT_SCR`; hardreset is controller-specific via `IDMA_CTL_RST_ATA` because SRST/SControl reset do not yield valid signatures.
- Dependencies/integration: PCI libata SATA driver using `sata_port_ops`, custom interrupt handler `inic_interrupt()`, and coherent DMA allocations for packet plus CPB table; resume reinitializes controller state if waking from suspend.
- Risks/study notes: production risk is explicit in comments and probe logs; result taskfile reporting is incomplete (`inic_qc_fill_rtf()` only trusts status/error); error handling depends on CPB response flags and port IRQ bits, so understanding corruption scenarios starts there.
