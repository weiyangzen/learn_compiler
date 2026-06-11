# Research: sources/binutils-gdb/sim/common/cgen-fpu.h

Source group: `group-000598-ad0dd5c8976c`
Grouped report: `Docs/researches/groups/group-000598-ad0dd5c8976c_research.md`

## `sources/binutils-gdb/sim/common/cgen-fpu.h`
- Purpose: declares the abstract FP API used by CGEN simulators.
- Important symbols/config: typedefs `SF`, `DF`, `XF`, `TF`; `CGEN_FPCONV_KIND`; `CGEN_FPU`; enormous `struct cgen_fp_ops` vtable; initializer declaration `cgen_init_accurate_fpu`.
- Dependencies/integration: lets each simulator choose an FP backend by filling the ops table, while semantic code calls through a uniform interface.
- Risks: very wide API surface, and many targets/backends may only populate subsets; callers must respect missing-operation cases.
- Study notes: this is the contract implemented partly by `cgen-accfp.c`.
