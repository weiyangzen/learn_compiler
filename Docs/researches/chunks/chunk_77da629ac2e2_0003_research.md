# Chunk Research: chunk_77da629ac2e2_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`
Line range: 4874-7291

## Scope

This chunk is a generated AMD GC 9.4.2 register bitfield mask header segment. It contains only preprocessor constants, not executable C. The constants describe bit shifts and masks for memory-address decode, graphics cache/error accounting, power/throttle, and GDS/GWS/OA virtual-memory registers.

The requested range starts inside the `GCEA_ADDRDEC_MISC_CFG` macro group: lines 4868-4873 contain the group label and first fields, while this chunk begins at `CH_MASK_DRAM__SHIFT`. The range ends inside `GDS_OA_VMID9`: this chunk includes its two shift macros, while the corresponding mask macros continue at lines 7292-7293.

## APIs and Definitions

The API surface is a large set of `#define` constants consumed by AMDGPU code through `#include "gc/gc_9_4_2_sh_mask.h"`. Each field normally has:

- `<REGISTER>__<FIELD>__SHIFT` giving the bit offset.
- `<REGISTER>__<FIELD>_MASK` giving the field mask, commonly using `L`-suffixed hexadecimal constants.

Major register families visible in this chunk:

- `GCEA_ADDRDEC_MISC_CFG` continuation: DRAM/GMI channel, chip-select, and row-mask fields plus masks for VCM/PCH/channel/CS/RM fields.
- `GCEA_ADDRDECDRAM_HARVEST_ENABLE` and `GCEA_ADDRDECGMI_HARVEST_ENABLE`: force-enable and force-value fields for B3/B4/B5 harvest bits.
- `GCEA_ADDRDEC0`, `GCEA_ADDRDEC1`, and `GCEA_ADDRDEC2`: repeated address decoder templates for primary and secondary chip-select regions. These include base-address registers for CS0-CS3 and SECCS0-SECCS3, address masks for CS01/CS23 and SECCS01/SECCS23, address geometry (`NUM_BANK_GROUPS`, `NUM_RM`, row/column/bank counts, `HI_COL_EN`), bank/row/column selectors, `BANK5`/`CHAN_BIT`, row-mask selectors, and even/odd row-MSB inversion controls.
- Address normalization and masking constants: `GCEA_ADDRNORM_MEGACONTROL_ADDR0/1`, `GCEA_ADDRNORMDRAM_MASKING`, and `GCEA_ADDRNORMGMI_MASKING`. `GCEA_ADDRNORMDRAM_GLOBAL_CNTL` and `GCEA_ADDRNORMGMI_GLOBAL_CNTL` appear as register comments with no field defines in this range.
- GCEA IO arbitration and client mapping: read/write `CLI2GRP_MAP0/1` for CID0-CID31 group assignments, combine-flush timers, group burst limits, age/queue/fixed/urgency priority coefficients, CID urgency masks, and read/write quantization threshold registers.
- GCEA miscellaneous/performance/error fields: `GCEA_MISC`, `GCEA_LATENCY_SAMPLING`, `GCEA_PERFCOUNTER_LO/HI`, `GCEA_PERFCOUNTER0_CFG`, `GCEA_PERFCOUNTER1_CFG`, `GCEA_PERFCOUNTER_RSLT_CNTL`, `GCEA_ERR_STATUS`, `GCEA_MISC2`, `GCEA_DRAM_BANK_ARB`, and `GCEA_ADDRDEC_SELECT`.
- `gc_ea_gceadec2` EDC/DSM fields: `GCEA_EDC_CNT`, `GCEA_EDC_CNT2`, `GCEA_EDC_CNT3`, `GCEA_DSM_CNTL`, `GCEA_DSM_CNTLA`, `GCEA_DSM_CNTL2`, and `GCEA_DSM_CNTL2A`. `GCEA_DSM_CNTLB` and `GCEA_DSM_CNTL2B` are present only as comments in this chunk.
- TCC/XBR/probe controls: `GCEA_TCC_XBR_CREDITS`, `GCEA_TCC_XBR_MAXBURST`, `GCEA_PROBE_CNTL`, and `GCEA_PROBE_MAP`.
- `gc_ea_pwrdec`: `GCEA_CGTT_CLK_CTRL` clock/stall/override fields.
- `gc_gccacdec`: CAC, DIDT, EDC, PCC, power-break, throttle, and indirect-index/data register masks, including `GC_CAC_CTRL_1/2`, `GC_CAC_AGGR_LOWER/UPPER`, `GC_DIDT_CTRL0/1/2`, `GC_DIDT_WEIGHT`, `GC_THROTTLE_CTRL`, `GC_THROTTLE_CTRL1/2`, `GC_EDC_CTRL`, `GC_EDC_CTRL1`, status/overflow/threshold/rolling-power fields, and `GC_CAC_IND_*` / `SE_CAC_IND_*`.
- `gc_gdsdec`: GDS configuration/status, protection-fault, EDC, DSM, OA EDC, and watchdog/CSB fields, including `GDS_CONFIG`, `GDS_CNTL_STATUS`, `GDS_ENHANCE2`, `GDS_PROTECTION_FAULT`, `GDS_VM_PROTECTION_FAULT`, `GDS_EDC_*`, `GDS_DSM_CNTL`, `GDS_DSM_CNTL2`, and `GDS_WD_GDS_CSB`.
- `gc_gdspdec`: per-VMID GDS resource partition macros. `GDS_VMID0_BASE/SIZE` through `GDS_VMID15_BASE/SIZE` define base and size fields, `GDS_GWS_VMID0` through `GDS_GWS_VMID15` define GWS base/size fields, and `GDS_OA_VMID0` through the beginning of `GDS_OA_VMID9` define OA masks.

## Control Flow

There is no runtime control flow in this chunk. Including translation units receive preprocessor constants that are later used in register read/modify/write expressions, golden register tables, interrupt/error handling, power management, or KFD setup code outside this file.

The only structural flow is textual:

- Register comment markers divide macro groups.
- `// addressBlock:` markers switch generated register namespaces: visible transitions include `gc_ea_gceadec2`, `gc_ea_pwrdec`, `gc_gccacdec`, `gc_gdsdec`, and `gc_gdspdec`.
- The repeated `GCEA_ADDRDEC0/1/2` sections form a generated template for three equivalent address decoder instances.
- The repeated VMID sections form generated tables of macros rather than C arrays; consumers must spell each register macro or use companion offset macros.

## State and Invariants

No storage is declared. The state represented here is hardware register state encoded as constants. Important invariants:

- Every shift/mask pair must match the hardware bit layout for GC 9.4.2/Aldebaran. A wrong mask can compile cleanly while reading or programming the wrong hardware bits.
- The `GCEA_ADDRDEC0/1/2` groups must remain structurally aligned. The same CS, SECCS, address-mask, address-config, bank/column/RM-select, and row-inversion fields recur with only the decoder index changed.
- The read/write IO priority groups assume four arbitration groups and CIDs 0-31. The map registers pack two-bit group fields; urgency masking packs one bit per CID across all 32 bits.
- The EDC and DSM registers encode many 1-bit or 2-bit counters/controls for separate memories. The naming distinguishes SEC, DED, SED, DSM irritator data, single-write enable, and error-injection delay selection; callers must not interchange these similarly shaped fields.
- `GCEA_PERFCOUNTER_LO` is a full 32-bit low counter, while `GCEA_PERFCOUNTER_HI` splits high counter and compare value into 16-bit halves.
- `GC_THROTTLE_CTRL*`, `GC_DIDT_*`, and `GC_EDC_*` fields model power/throttle behavior. Their masks include enable, override, reset, pattern, threshold, and performance-counter controls.
- GDS VMID base/size registers use consistent base and size masks, while GWS VMID registers pack base in low bits and size at bit 16. OA VMID registers pack mask in low 16 bits and unused bits in the upper half, but the requested range stops before the `GDS_OA_VMID9` masks.

## Dependencies

- This header is protected by the file-level guard defined near the top of the file, outside this chunk.
- The exact register addresses are not in this file. Consumers need the companion `gc_9_4_2_offset.h` macros such as `mm...` names to pair offsets with these bitfield masks.
- Repository search shows the exact GC 9.4.2 offset and mask headers are included by `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_aldebaran.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_2.c`.
- The field constants depend on AMD hardware register specifications and the generation process that produced the `asic_reg/gc` headers. No generator metadata is present in this chunk.
- Some macro names are shared across ASIC-generation headers, so include ordering and ASIC-specific source files determine which version of a generic name such as `GC_DIDT_CTRL0__DIDT_CTRL_EN_MASK` is visible.

## Risks

- Because these are untyped macros, C compilation usually cannot catch semantically wrong shifts, overlapping masks, stale hardware fields, or use of a mask with the wrong register.
- The requested chunk starts in the middle of `GCEA_ADDRDEC_MISC_CFG`; reviewing only this range misses the comment marker and earlier VCM/PCH shift definitions.
- The requested chunk ends in the middle of `GDS_OA_VMID9`; a per-register consumer needs lines 7292-7293 for `MASK_MASK` and `UNUSED_MASK`.
- Similar repeated names across `GCEA_ADDRDEC0/1/2`, CS01/CS23, primary/secondary CS, read/write priority, and VMID0-15 increase copy/paste risk in consumers and in any regenerated diffs.
- Fields with hardware side effects are present as plain constants: `CLEAR`, `CLEAR_ALL`, reset bits, force-stall/override bits, error-injection enables, block-request bits, fault status bits, and throttle controls. A consumer using these masks in a broad read/modify/write path could unintentionally clear status or change power/error-injection behavior.
- Address decode and normalization masks directly affect memory channel/chip-select/bank/row/column interpretation. Wrong values can corrupt memory routing or make diagnostics misleading.
- The chunk contains comment-only register headings (`GCEA_ADDRNORMDRAM_GLOBAL_CNTL`, `GCEA_ADDRNORMGMI_GLOBAL_CNTL`, `GCEA_DSM_CNTLB`, `GCEA_DSM_CNTL2B`) with no visible fields, so a consumer expecting field macros for those registers must look elsewhere or treat them as no-field registers.
- Generic macro names can collide if multiple ASIC `*_sh_mask.h` files are included into the same translation unit without isolation.

## Unresolved Cross-Chunk References

- Lines before 4874 contain the beginning of `GCEA_ADDRDEC_MISC_CFG`, including the register comment and VCM/PCH shift definitions.
- Lines after 7291 contain the `GDS_OA_VMID9` mask macros and the continuation of `GDS_OA_VMID10` and later OA VMID definitions.
- Register offset macros for all fields in this chunk are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h`, not in this mask header chunk.
- The actual write/read sites that use these masks are outside the chunk, primarily in Aldebaran-specific AMDGPU and KFD code, plus any shared macros that operate on `mm...` offset and `__MASK`/`__SHIFT` pairs.
- Hardware reset values, access permissions, write-one-to-clear semantics, and generated-source provenance are not visible in this chunk.
