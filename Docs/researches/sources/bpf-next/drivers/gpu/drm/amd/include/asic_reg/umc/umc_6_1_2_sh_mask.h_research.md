# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_1_2_sh_mask.h

Source group: `group-001557-a899aa19abef`
Grouped report: `Docs/researches/groups/group-001557-a899aa19abef_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_1_2_sh_mask.h`
- Purpose: bitfield definitions for the `_ARCT` UMC 6.1.2 register set.
- Important symbols/configuration: mirrors 6.1.1 semantics almost exactly, but every symbol carries `_ARCT`; includes ECC count select/count and full 64-bit MCA status/address decoding with `LSB` in `ADDRT0`.
- Dependencies: tightly coupled to `umc_6_1_2_offset.h`; intended for code paths specialized to the ARCT variant.
- Integration role: provides the field-level ABI for ECC statistics and machine-check interpretation on this UMC variant.
- Risks: near-duplicate content increases maintenance risk if one generation is updated without the other; because fields are renamed rather than structurally different, incorrect header inclusion could silently compile while targeting wrong offsets.
- Study notes: treat this as a variant alias set; compare against 6.1.1 for semantic understanding and against 12.0.0 for actual layout differences.
