# Research: sources/bpf-next/arch/xtensa/variants/test_kc705_be/include/variant/tie-asm.h

Source group: `group-000959-6926c6a59aea`
Grouped report: `Docs/researches/groups/group-000959-6926c6a59aea_research.md`

## `sources/bpf-next/arch/xtensa/variants/test_kc705_be/include/variant/tie-asm.h`
- Purpose: assembler save/restore macros for both optional non-CP state and the `AudioEngineLX` coprocessor state.
- Important symbols/config: NCP macros preserve `THREADPTR`, accumulators, `BR`, `SCOMPARE1`, `M0..M3`. CP1 macros `xchal_cp1_store/load` save user regs `AE_*`, register files `aep0..7`, and `aeq0..3`; CP1 state requires `120` bytes and `8`-byte alignment.
- Dependencies: Xtensa HAL save-area framework plus AudioEngineLX-specific instructions (`ae_sp24x2s.i`, `ae_sq56s.i`, `ae_lp24x2.i`, `ae_lq56.i`).
- Integration role: critical for exception/context switching on cores with HiFi2/AudioEngineLX enabled.
- Risks/study notes: pointer arithmetic inside CP1 save/load macros is nontrivial and must stay consistent with `tie.h`; empty store/load macros are explicitly provided for other CP slots.
