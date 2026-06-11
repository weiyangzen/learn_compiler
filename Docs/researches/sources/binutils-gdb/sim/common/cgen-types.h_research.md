# Research: sources/binutils-gdb/sim/common/cgen-types.h

Source group: `group-000598-ad0dd5c8976c`
Grouped report: `Docs/researches/groups/group-000598-ad0dd5c8976c_research.md`

## `sources/binutils-gdb/sim/common/cgen-types.h`
- Purpose: foundational CGEN scalar and address typedefs plus mode enumeration.
- Important symbols/config: `MODE_TYPE`, target scalar typedefs `QI/HI/SI/DI` etc., `ADDR`/`IADDR`, helper macros `GETLODI`, `MAKEDI`; config knobs `SIM_HAVE_ADDR_RANGE`, `DI_FN_SUPPORT`.
- Dependencies/integration: included early because `sim-base.h` and generated code depend on these types before `cgen-sim.h` is usable.
- Risks: `ADDR` and `IADDR` are aliases of `unsigned_address`, so width follows broader simulator configuration; some DI support varies by compiler.
- Study notes: this file defines the type vocabulary used almost everywhere in CGEN support.
