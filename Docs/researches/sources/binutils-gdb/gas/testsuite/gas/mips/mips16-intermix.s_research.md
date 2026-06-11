# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-intermix.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-intermix.s`
Large interoperability test for mixed `nomips16`/`mips16` code paths across integer, double, and mixed-signature calls. Key symbols are paired `m32_*`/`m16_*` functions, driver functions `f32` and `f16`, and many `.mips16.fn.*` / `.mips16.call*` stubs; dependencies are visible libcalls such as `__mips16_fixdfsi`, `__mips16_floatsidf`, `__mips16_ret_df`, and `__mips16_adddf3`. Its role is to verify GAS emits correct ABI glue, stub sections, and FPU/register marshaling when intermixing encodings; the main risk is silent regressions in argument shuffling, return-value conventions, and delay-slot/reorder handling. Study note: compare each `m32_*` body against its `m16_*` counterpart to see exactly where helper calls or stub sections become necessary.
