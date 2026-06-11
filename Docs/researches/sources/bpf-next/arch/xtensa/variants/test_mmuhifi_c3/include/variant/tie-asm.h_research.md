# Research: sources/bpf-next/arch/xtensa/variants/test_mmuhifi_c3/include/variant/tie-asm.h

Source group: `group-000960-08d1b3e6b996`
Grouped report: `Docs/researches/groups/group-000960-08d1b3e6b996_research.md`

## `sources/bpf-next/arch/xtensa/variants/test_mmuhifi_c3/include/variant/tie-asm.h`
Assembler save/restore definitions for the `test_mmuhifi_c3` TIE state. Similar purpose to the kc705 version, but the preserved state is much smaller and matches HiFi2-era register files.

Important symbols:
- Selection flags: same `XTHAL_SAS_*` bitmask scheme.
- NCP save/restore: `xchal_ncp_store/load` only cover `BR`, `SCOMPARE1`, and `THREADPTR`.
- CP1 save/restore: `xchal_cp1_store/load` handle `AudioEngineLX` state using `AE_SP24X2S.I` / `AE_SQ56S.I` on store and `AE_LP24X2.I` / `AE_LQ56.I` on load, plus user regs `AE_OVF_SAR`, `AE_BITHEAD`, `AE_TS_FTS_BU_BP`, `AE_SD_NO`.
- Scratch count remains minimal: `XCHAL_NCP_NUM_ATMPS=1`, `XCHAL_CP1_NUM_ATMPS=1`.

Dependencies/integration:
- Depends on external assembler save-area helpers and TIE instruction support.
- Kernel context-switch / exception assembly for this variant must use these macros or exact equivalent layout.

Risks/study notes:
- Store/load pointer arithmetic differs from the kc705 version; here the layout is 112 bytes and the load path jumps forward before reloading packed regfiles.
- The register names and instruction forms (`aep*`, `aeq*`) show this is a different audio engine ABI than the kc705 HiFi3 variant.
- No `alloc` parameter support here; interface is simpler than the newer header.
