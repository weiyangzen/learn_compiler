# Research: sources/bpf-next/include/linux/mfd/bd9571mwv.h

Source group: `group-003774-7007ae947668`
Grouped report: `Docs/researches/groups/group-003774-7007ae947668_research.md`

## `sources/bpf-next/include/linux/mfd/bd9571mwv.h`
- Purpose: register map and IRQ definitions for ROHM BD9571MWV-M / BD9574MWF-M PMICs.
- Important symbols: product/vendor ID registers and expected values; address macros for backup, AVS/DVFS, GPIO, protection/error, interrupt, and BD9574-only blocks; IRQ enum `bd9571mwv_irqs`.
- Dependencies/integration: depends on `device` and `regmap`; intended as the shared hardware contract for MFD children such as regulators, GPIO, reset/error monitors.
- Risks: mixed support for two related chips is encoded in one namespace, with some registers only valid on `BD9574MWF`. Consumers must gate those accesses on product code. Interrupt bits live both as raw registers and logical enum IDs, so mapping must stay synchronized elsewhere.
- Study notes: AVS/DVFS (`*_VID`, `DVFS_*`) and backup/error blocks are the distinctive areas to inspect when tracing board power sequencing behavior.
