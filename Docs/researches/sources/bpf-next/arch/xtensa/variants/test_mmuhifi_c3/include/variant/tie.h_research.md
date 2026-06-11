# Research: sources/bpf-next/arch/xtensa/variants/test_mmuhifi_c3/include/variant/tie.h

Source group: `group-000960-08d1b3e6b996`
Grouped report: `Docs/researches/groups/group-000960-08d1b3e6b996_research.md`

## `sources/bpf-next/arch/xtensa/variants/test_mmuhifi_c3/include/variant/tie.h`
C metadata for the `test_mmuhifi_c3` TIE configuration. It documents the smaller `AudioEngineLX` save area and the optional non-coprocessor state.

Important symbols:
- Coprocessor inventory: `XCHAL_CP_NUM=1`, only CP1 present, `XCHAL_CP_MASK=0x02`.
- Save-area sizing: `XCHAL_CP1_SA_SIZE=112`, `XCHAL_NCP_SA_SIZE=12`, `XCHAL_TOTAL_SA_SIZE=128`.
- Save lists: `XCHAL_NCP_SA_LIST(s)` covers `br`, `scompare1`, `threadptr`; `XCHAL_CP1_SA_LIST(s)` covers `ae_*` user regs and register files `aep0..aep7`, `aeq0..aeq3`.
- `XCHAL_OP0_FORMAT_LENGTHS` gives per-op0 instruction lengths.

Dependencies/integration:
- Used by generic save-area expansion, debug, and ABI-aware tooling.
- Must match the assembly macros in `tie-asm.h`.

Risks/study notes:
- The CP1 state is significantly smaller than the kc705 variant; cross-variant code must key off these macros, not hard-coded sizes.
- `ae_ovf_sar` is recorded as 7 bits here and `ae_sd_no` as 28 bits, reflecting packed architectural definitions rather than plain 32-bit semantics.
- No byte0 full table here, unlike the kc705 header.
