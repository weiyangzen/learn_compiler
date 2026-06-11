# Research: sources/binutils-gdb/opcodes/aarch64-sys-regs.def

Source group: `group-000534-cae209f7e85b`
Grouped report: `Docs/researches/groups/group-000534-cae209f7e85b_research.md`

## `sources/binutils-gdb/opcodes/aarch64-sys-regs.def`

This file is a data-only AArch64 system register catalog for the GNU opcodes layer, written as an X-macro include file. Each `SYSREG(name, encoding, flags, features)` entry binds an assembler-visible register name to its architectural encoding, access/alias metadata, and ISA feature requirements. The header explicitly says it is also consumed by GCC and must stay synchronized there.

Important symbols/configuration visible here are `SYSREG`, `CPENC(...)`, `AARCH64_FEATURE(...)`, `AARCH64_FEATURES(...)`, `AARCH64_NO_FEATURES`, and flag bits such as `F_REG_READ`, `F_REG_WRITE`, `F_REG_128`, `F_REG_ALIAS`, and `F_DEPRECATED`. `CPENC` encodes the system-register selector tuple; the feature macros gate availability on extensions like `POE2`, `SME`, `SVE`, `RAS`, `MEMTAG`, `GCIE`, `V8_8A`, `V9_5A`, etc. The table covers many architectural families visible in the names: base control/state registers, AMU/PMU/SPMU counters, BRBE, GIC CPU interface (`icc_*`, `ich_*`), trace/debug (`trc*`, `dbg*`), translation/MPU registers, and newer masking/alias registers (`*mask*`, `*alias*`).

Its integration role is to centralize register knowledge for code that parses, validates, and encodes AArch64 system-register operands. The file’s structure suggests consumers generate lookup tables or matcher logic by redefining `SYSREG` before inclusion. Because entries include both name and feature gate, this file is part of the ABI/tooling boundary: assembler acceptance, disassembler naming, and compiler-recognized sysreg identifiers all depend on it.

Main risks are maintenance and correctness drift rather than algorithmic bugs. The file is extremely large and repetitive, so typos, off-by-one numbering mistakes, wrong `CPENC` fields, or wrong feature annotations are easy to introduce. There are also subtle cases where the same encoding appears under multiple names or modes with different flags, such as read/write splits and alias entries; if flags are wrong, tooling could permit illegal access directions or choose the wrong printed name. The explicit cross-project sync requirement with GCC is another risk surface.

Study notes: read this as a declarative schema, not executable code. The fastest way to understand it is by pattern families: numbered register banks (`amevcntr*`, `pmevcntr*`, `trcacvr*`), EL variants (`_el1`, `_el12`, `_el2`, `_el3`), feature-added mask/alias registers, and access-only distinctions via flags. Comments like `/* AMUv1 */`, `/* SRMASK */`, `/* TRBE */` are useful anchors for grouping architectural additions.
