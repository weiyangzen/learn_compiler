# Research: sources/binutils-gdb/sim/m32r/cpuall.h

Source group: `group-000621-87c6b3f64979`
Grouped report: `Docs/researches/groups/group-000621-87c6b3f64979_research.md`

## `sources/binutils-gdb/sim/m32r/cpuall.h`
- Purpose: umbrella include that selects the generated CPU/decode/engine headers for each M32R simulator family.
- Important symbols/config: conditional inclusion on `WANT_CPU_M32RBF`, `WANT_CPU_M32RXF`, `WANT_CPU_M32R2F`; exported machine descriptors `m32r_mach`, `m32rx_mach`, `m32r2_mach`.
- Dependencies: family-specific `eng*.h`, `cpu*.h`, `decode*.h`. When no `WANT_CPU` is defined, it provides minimal generic `argbuf` and `scache` definitions.
- Integration role: central dispatch header letting shared code compile either against a concrete family or against a family-agnostic placeholder layout.
- Risks: build behavior depends heavily on preprocessor state; incorrect `WANT_CPU_*` defines will pull in the wrong family ABI or leave only the stripped generic fallback types.
- Study notes: this file is the easiest way to see the supported M32R simulator variants and how the generated headers are partitioned.
