# Research: sources/bpf-next/arch/xtensa/variants/test_kc705_hifi/include/variant/tie-asm.h

Source group: `group-000960-08d1b3e6b996`
Grouped report: `Docs/researches/groups/group-000960-08d1b3e6b996_research.md`

## `sources/bpf-next/arch/xtensa/variants/test_kc705_hifi/include/variant/tie-asm.h`
Assembler-side save/restore macro definitions for this variant’s optional state and TIE/copressor state. It encodes the exact context-switch ABI for non-core Xtensa registers.

Important symbols:
- Selection bitmasks: `XTHAL_SAS_*` classify optional vs TIE state, compiler-used vs not, and caller/callee/global ABI handling.
- Non-coprocessor macros: `xchal_ncp_store` / `xchal_ncp_load` save `THREADPTR`, `ACCLO`, `ACCHI`, `M0..M3`, `BR`, `SCOMPARE1` depending on `select`/`alloc`.
- Coprocessor-1 macros: `xchal_cp1_store` / `xchal_cp1_load` for `AudioEngineLX`, saving user regs `AE_*`, register file `aed0..aed15`, and `u0..u3`.
- Scratch requirements: `XCHAL_NCP_NUM_ATMPS=1`, `XCHAL_CP1_NUM_ATMPS=1`, `XCHAL_SA_NUM_ATMPS=1`.

Dependencies/integration:
- Relies on assembler helpers like `xchal_sa_start` / `xchal_sa_align` defined elsewhere in Xtensa HAL assembly support.
- Uses Xtensa/TIE assembler mnemonics such as `rur.THREADPTR`, `AE_S64.I`, `AE_SALIGN64.I`; kernel context-switch / exception code must match these layouts.

Risks/study notes:
- Save-area offsets are manually advanced with `.Lxchal_ofs_` / `.Lxchal_pofs_`; any inconsistency with `tie.h` save-area metadata is fatal.
- `continue`, `ofs`, `select`, `alloc` make these macros reusable in larger save sequences; understanding partial-save behavior matters for exception paths.
- Empty macros for unconfigured coprocessors avoid conditional assembly elsewhere.
