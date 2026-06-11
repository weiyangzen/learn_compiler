# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-cfg-pstop.c

Source group: `group-001901-0268a5f76424`
Grouped report: `Docs/researches/groups/group-001901-0268a5f76424_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-cfg-pstop.c`
- Purpose: Declares an ETMv4 feature that raises an external trigger on a specific kernel address and a `panicstop` configuration that uses it.
- Important symbols: `gen_etrig_params` default the watched `address` to `(u64)panic`; `gen_etrig_regs` programs a resource selector, comparator value/attributes, and `TRCEVENTCTL0R`; `pstop_etm4x` references the feature by name.
- Dependencies: ETMv4-only build path, ETM register macros, and the generic config descriptor layer.
- Integration role: exported to preload via `coresight-cfg-preload.h`, letting the syscfg layer offer a ready-made “stop ETM on kernel panic” configuration.
- Risks/study notes: using the function pointer value of `panic` as a default parameter assumes the traced kernel text address is meaningful for the target ETM configuration and address comparison semantics.
