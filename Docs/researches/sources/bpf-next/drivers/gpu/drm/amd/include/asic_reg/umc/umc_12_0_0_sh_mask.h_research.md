# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_12_0_0_sh_mask.h

Source group: `group-001557-a899aa19abef`
Grouped report: `Docs/researches/groups/group-001557-a899aa19abef_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_12_0_0_sh_mask.h`
- Purpose: bitfield definitions for the UMC 12.0.0 offsets above.
- Important symbols/configuration: `UMCCH0_OdEccCntSel` selects/counts ECC classes and interrupt mode; `UMCCH0_OdEccErrCnt` exposes count, overflow, and clear; `MCA_UMC_UMC0_MCUMC_STATUST0` is a dense 64-bit MCA status layout with error code/ext, address LSB, core id, scrub/poison/deferred/UECC/CECC, validity and overflow bits; `MCA_UMC_UMC0_MCUMC_ADDRT0` carries a 56-bit error address plus reserved high bits.
- Dependencies: tightly coupled to the offset header and to code that reads/writes 64-bit MCA registers correctly.
- Integration role: supports ECC accounting and postmortem decoding of memory-controller machine-check events.
- Risks: 64-bit masks use `L` suffixes, so correctness depends on kernel/compiler data-model assumptions; reserved fields should be ignored on write and masked on read; status decoding is easy to misread because many fault-severity bits are adjacent.
- Study notes: the status register is the core item worth memorizing; split it into payload (`ErrorCode`, `AddrLsb`, `ErrCoreId`) and qualifiers (`Poison`, `UECC`, `CECC`, `UC`, `Val`, `Overflow`).
