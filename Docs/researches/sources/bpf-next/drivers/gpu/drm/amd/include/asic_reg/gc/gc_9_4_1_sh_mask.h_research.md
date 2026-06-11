# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_1_sh_mask.h

Source group: `group-001473-e777a6675947`
Grouped report: `Docs/researches/groups/group-001473-e777a6675947_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_1_sh_mask.h`
- Purpose: companion bitfield-definition header for GC 9.4.1 registers. It defines `__SHIFT` and `__MASK` macros used to extract or compose fields inside register values from the offset header.
- Important symbols/configuration: the file is dominated by ECC/EDC reporting fields across blocks: command processor (`CPF_*`, `CPG_*`, `CPC_*`, `DC_*`), GDS (`GDS_EDC_*`), shader/SQ (`SPI_EDC_CNT`, `SQC_EDC_CNT*`, `SQ_EDC_*`), texture/cache (`TA_EDC_CNT`, `TD_EDC_CNT`, `TCP_EDC_CNT*`, `TCC_EDC_CNT*`, `TCA_EDC_CNT`, `TCI_EDC_CNT`), GCEA (`GCEA_EDC_CNT*`, `GCEA_ERR_STATUS`), UTCL2/VML2 ECC controls, RLC ECC counters, and `GRBM_GFX_INDEX` selector fields for instance/SH/SE broadcast control.
- Dependencies: designed to be used with the register-offset header and caller-side MMIO helpers/macros. There are no helper functions here, only constants; consumers must supply masking/shifting logic correctly.
- Integration role: enables driver code to interpret hardware status/error counters and program selector/index registers without hardcoding bit positions. This is binary-interface-critical because field placement must match silicon exactly.
- Risks: there is no type safety or width checking; misuse of shift/mask pairs can corrupt register programming. Many counters pack multiple 2-bit or byte-sized subfields into one 32-bit value, so sign/width mistakes are easy. `UNUSED` masks mark reserved bits that callers should preserve/ignore. `TA_EDC_CNT` is duplicated in two sections, again identical here but a generation-maintenance hazard. The `L` suffix on masks assumes C long literals are acceptable in all inclusion contexts.
- Study notes: this file is most useful when read alongside the matching `mm...` offset definitions. Focus first on selector/config registers like `GRBM_GFX_INDEX`, then on telemetry groups where repeated naming patterns (`SEC_COUNT`, `DED_COUNT`, `*_MASK`) make the layout predictable. `GCEA_ERR_STATUS` is one of the few non-counter status/control layouts and is worth separate attention because it mixes status bits with clear/busy/error flags.
