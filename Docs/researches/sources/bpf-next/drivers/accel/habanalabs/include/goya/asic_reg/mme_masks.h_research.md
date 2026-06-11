# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mme_masks.h

Source group: `group-001009-d4d4c75db2eb`
Grouped report: `Docs/researches/groups/group-001009-d4d4c75db2eb_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mme_masks.h`
Large bitfield definition set for the core MME execution block. Important symbol groups include architectural state and addressing (`MME_ARCH_*`), command header packing (`HEADER`, kernel sizes, associated dims, data types), quantized/GEMMLOWP support (`GEMMLOWP_ZP`, `GEMMLOWP_EXPONENT`), ROI/stride/loop/spatial programming for A/B/C tensors, sync-object messaging, execution controls (`MME_CMD`, `RESET`, `STALL`), debug memory access, credit/AGU/SBA/SBB/SBC/WBC/TE tuning, interrupt/status masks, and four shadow contexts (`MME_SHADOW_0..3_*`) that largely mirror the live architectural register set.

Dependencies are on `mme_regs.h` for addresses and on driver logic that interprets the hardware programming model. Integration role is central: this header provides the field-level ABI for building MME descriptors or directly programming execution/state registers. Risks are high because the register model is dense and stateful: mismatched tensor dimensions, invalid data type fields, wrong shadow-bank use, or incorrect ASID/MMBP settings can misprogram execution or memory access. Study note: the duplicated shadow register field definitions strongly suggest hardware context staging/double-buffering, and the A/B/C ROI arrays expose a multidimensional tensor engine rather than a simple matrix unit.
